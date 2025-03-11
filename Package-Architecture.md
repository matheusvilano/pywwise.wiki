# Overall Structure
Inside the root `pywwise` package, you will find essential modules (used across the entire project) and subpackages. The most important subpackage is `ak`, which aims to mirror the [WAAPI](https://www.audiokinetic.com/en/library/2023.1.4_8496/?source=SDK&id=waapi_index.html) namespaces.

# The Framework
The `__init__` module in the `pywwise` package provides factory functions (e.g. for initializing connections) and debug/utility functions (e.g. for logging messages). Additionally, **it imports all outward-facing types, functions, etc**, so PyWwise users can easily import from PyWwise modules without deep nested paths. Examples:
- `from pywwise.enums import EObjectType` becomes `from pywwise import EObjectType`
- `from pywwise.waapi.ak.ak import WwiseConnection` becomes `from pywwise import WwiseConnection`. 
- `from pywwise.objects.sound import Sound` becomes `from pywwise import Sound`.

This is true for **any** other commonly used types, functions, etc. Of course, nothing prevents users from using the long imports, but PyWwise highly values versatility and intuition. That being said, whenever you are adding a new module, **you must consider what to expose to users directly via `pywwise` (using its `__init__` module).

