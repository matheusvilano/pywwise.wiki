# Wwise Connections

## How to Connect

To initialize a connection to Wwise (Authoring or Console), call `new_waapi_connection` and store its return value (which is an instance of `WwiseConnection`). To enhance readability, **name that variable `ak`** (or `_ak`, if protected). That will ensure that your WAAPI functions and events (topics) mirror those listed in the [official Audiokinetic documentation](https://www.audiokinetic.com/en/library/edge/?source=Help&id=welcome_to_wwise). The only exception to this rule should be **in case you have multiple connections at a time**, in which case it might make sense to have other variable names.

```python
from pywwise import new_waapi_connection
ak: WwiseConnection = new_waapi_connection()  # This is a "factory function" for `WwiseConnection` objects
```

Although possible to bypass `new_waapi_connection` and instantiate a `WwiseConnection` directly, it is not recommended to do that, as future versions of PyWwise **might** modify that class. Using `new_waapi_connection` ensures that you will always get a valid connection object.

## Customizing a Connection

`new_waapi_connection` has tons of parameters to help you define your connection. Its main additional capabilities are:
- non-local connections (e.g. connecting to a coworker's instance of Wwise over LAN or WAN).
- defining a connection as a debug and/or console connection.
- specifying a **watchlist** (which defines what objects should trigger the event `ak.wwise.core.object.property_changed`).

## Ending a Connection

A `WwiseConnection` can be ended either **manually** or **automatically** (using a `with` context).

```python
from pywwise import new_waapi_connection

ak: WwiseConnection = new_waapi_connection()
# Some code here...
ak.disconnect()  # Manual disconnection.

with new_waapi_connection() as ak:
    pass  # Placeholder; you would have some code here.

# Exiting the `with` block will prompt the connection to end automatically.
```

# Basics of WAAPI

## Calling WAAPI Functionns

With an active `WwiseConnection` stored in a variable called `ak`, all you have left to do is explore! **All** functions are fully documented: behaviour, parameters, return values, exceptions, etc. The simplest possible example is pinging Wwise:

```python
from pywwise import new_waapi_connection

ak: WwiseConnection = new_waapi_connection()

is_success = ak.wwise.core.ping()  # Returns `True` if Wwise is connected *and* available (no dialog boxes).
print(f"Wwise Available: {is_success}")

ak.disconnect()
```

And here is a more complex example that uses the Wwise Authoring Query Language to fetch Wwise objects with spaces (` `) in their names and then rename the objects as to remove those spaces:

```python
from pywwise import new_waapi_connection

ak: WwiseConnection = new_waapi_connection()

waql_query = f'$ where Name : " "'

# The function `get` returns a `tuple` containing `WwiseObjectInfo` instances.
for wwise_object_info in ak.wwise.core.object.get(waql_query):

    if " " not in wwise_object_info.name
        continue  # No spaces found!

    name_fixed = wwise_object_info.name.replace(" ", "")  # Remove any spaces.
    ak.wwise.core.object.set_name(wwise_object_info.guid, name_fixed)

ak.disconnect()
```

Now, here is another example where a Wwise Event called "Begin_Ambience` currently playing from Wwise’s transport is forced to stop all of its playback.

```python
from pywwise import new_waapi_connection, Name, EActionOnEventType, EFadeCurve

ak: WwiseConnection = new_waapi_connection()

# For the purposes of learning, let's break the arguments down
event = Name("Begin_Ambience")  # `Name` is a `str`-like type with some added behind-the-scenes features
action = EActionOnEventType.STOP  # We want to force the event to stop.
obj = GameObjectID.get_transport()  # `GameObjectID` is an `int`-like type with added features behind the scenes!
fade = EFadeCurve.LOG1  # The default fade would be `LINEAR`, but let's override it.

has_succeeeded = ak.soundengine.execute_action_on_event(event, action, obj, fade)  # `True` if the event stopped.

if not has_succeeded:
    print(f"ERROR: Failed to stop Wwise Event.")

ak.disconnect()
```

## Subscribing to WAAPI Topics

WAAPI uses the term "topic", but PyWwise prefers "event" and will stick to that throughout this Wiki. PyWwise uses the custom `RefEvent` type to **define an event**. A `RefEvent` is essentially a `list[Callable]` with **some** type-check and some great **sugar syntax**. Here is an example that prints information about objects selected in Wwise:

```python
from pywwise import new_waapi_connection, WwiseObjectInfo

ak: WwiseConnection = new_waapi_connection()

def display_info(info: tuple[WwiseObjectInfo, ...]):
    for entry in info:
        print(f"Name: {entry.name} | GUID: {entry.guid}")

ak.wwise.core.ui.selection_changed += display_info

# From then on, selected objects will keep on being printed to the console.
# ...
# ...

ak.wwise.core.ui.selection_changed -= display_info

# No more printing!
# ...
# ...

ak.disconnect()
```

# Working with Wwise Objects

## Cached Data

You will notice that many WAAPI-powered PyWwise functions and events return instances of type `WwiseObjectInfo`. This type is a `dataclass` that contains a few cached values:
- the object's `GUID` (Globally-Unique Identifier)
- the object's type, represented as an `EObjectType`.
- the object's `Name` (which may or may not be unique, depending on the type).
- the object's `ProjectPath`.
- a `dict` containing other requested information, which can be accessed by providing `str` or `EReturnOptions` values for keys.

Here is an example using a WAQL query to fetch the master audio `Bus` object **and its user _Notes_**.

```python
from pywwise import new_waapi_connection, Name, EReturnOptions

ak: WwiseConnection = new_waapi_connection()

# Run a query to fetch the default master bus, ensuring a single result with `take 1`.
waql_query = f'$ from type Bus where Name = "Master" take 1'
master_bus_info = ak.wwise.core.object.get(waql_query, EReturnOptions.NOTES)

if not master_bus_info:  # Empty!
    print("ERROR: Master bus object not found.")

master_bus_info = master_bus_info[0]  # Convert from tuple[WwiseObjectInfo] to just `WwiseObjectInfo`.

print(f"Master Bus | GUID: {master_bus_info.guid} | Notes: {master_bus_info.other[EReturnOptions.NOTES]}")

ak.disconnect()
```

It is important to keep in mind that **if something about this object changes in Wwise, the information contained in its `WwiseObjectInfo` will NOT be updated**! If that is the behaviour you are looking for, you should be using `WwiseObject` instead.

## Queried Data

Assuming you have a `WwiseObjectInfo` object, it is quite easy to convert it to a `WwiseObject`. You can use `pywwise.new_object_connection`, which is essentially a **factory function for `WwiseObject` instances**. This function will **automatically detect the type of object you are passing to it**, and will use a matching `WwiseObject` **subclass** for the new instance. Example: if the provided `WwiseObjectInfo` has `EObjectType.SOUND` for its `type` value, a `WwiseObject` of type `Sound` will be created.

This might seem pointless at first, but the magic is what comes next: **PyWwise offers getters and setters for all `WwiseObject` subclasses**. The data is **queried** instead of **cached**, ensuring that a `WwiseObject` instance is always in sync with Wwise. Here is example involving updating 3D positioning information on a `Sound` object:

```python
from pywwise import new_waapi_connection, new_object_connection

ak: WwiseConnection = new_waapi_connection()

waql_query = f'$ from type Sound where Name = "Ambience_Background_Forest" take 1'
amb_info = ak.wwise.core.object.get(waql_query)

if not amb_info:  # Empty!
    print("ERROR: Sound object not found.")

# You will need both both the `WwiseObjectInfo` and the `WwiseConnection` to instantiate a `WwiseObject!
amb_info = amb_info[0]  # Convert from tuple[WwiseObjectInfo] to just `WwiseObjectInfo`.
amb_obj: Sound = new_object_connection(amb_info, ak)  # You MUST explicitly specify the type for IntelliSense to work.

print(f"LOG: 3D positioning is currently set to {amb_info.position_3d}")  # `E3DPosition.EMITTER`, by default.

amb_obj.override_positioning = True
amb_obj.position_3d = E3DPosition.LISTENER_WITH_AUTOMATION

print(f"LOG: 3D positioning is now set to {amb_info.position_3d}")  # Now `E3DPosition.LISTENER_WITH_AUTOMATION`.

ak.disconnect()
```

A few key notes to keep in mind:
- You MUST use the `my_var: MyType` syntax when storing the return value of `new_object_connection`, or IntelliSense/auto-completion will NOT work in your IDE!
- If you call `ak.disconnect`, your `WwiseObject` instances will NOT be able to get or set any data. The `WwiseObject` instance will still exist, but it will be virtually useless.