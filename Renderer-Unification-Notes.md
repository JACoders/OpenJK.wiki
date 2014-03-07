What problems would we run into if we try to use one renderer for SP and MP and how can they be fixed?

In general: There are differences between SP and MP so at startup a mode should be selected, changing a global setting which would then result in the desired behavior.

Problems:

* differing enums. They could be translated at runtime.
* differing structs. They could be translated at runtime.