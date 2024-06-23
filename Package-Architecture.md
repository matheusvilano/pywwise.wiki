# Overall Structure
The PyWwise package is loosely based on the [WAAPI](https://www.audiokinetic.com/en/library/2023.1.4_8496/?source=SDK&id=waapi_index.html) namespaces.
* `pywwise`
    * `ak`
        * `soundengine`
            * ...
        * `wwise`
            * ...
        * `ak.py`
    * `__init__.py`
    * `enums.py`
    * `structs.py`
    * `types.py`

# Usage Summary
The module `ak` (file) defines the class `Ak`, which encapsulates instances of all other classes inside the subpackage `ak` (folder). Although encapsulation is not the best solution, it was necessary so all names/identifiers remained Pythonic while also following the WAAPI URI names.

To connect to an instance of Wwise (Authoring or Console), a factory function is provided: `pywwise.new` (which is defined inside `__init__.py`. This function returns an instance of `Ak` connected to an instance of Wwise (the default IP is `127.0.0.1`), which ideally be stored in a variable (which is usually called `ak`).

# Common PyWwise Imports
* `pywwise` (so `pywwise.new` is in scope)
* `pywwise.types` (all the primitive-like types are defined there, alongside aliases to common built-in types)
* `pywwise.enums` (tons of useful enumerations)
* `pywwise.structs` (tons of useful dataclasses)