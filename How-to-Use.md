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

# WAAPI: Calls and Subscriptions

## Calling WAAPI Functionns

With an active `WwiseConnection` stored in a variable called `ak`, all you have left to do is explore! **All** functions are fully documented: behaviour, parameters, return values, exceptions, etc. The simplest possible example is pinging Wwise:

```python
from pywwise import new_waapi_connection
ak: WwiseConnection = new_waapi_connection()
ak.wwise.core.ping()  # Returns `True` if Wwise is connected *and* available (no dialog boxes).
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
```