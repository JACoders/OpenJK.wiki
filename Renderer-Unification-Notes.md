What problems would we run into if we try to use one renderer for SP and MP and how can they be fixed?

In general: There are differences between SP and MP so at startup a mode should be selected, changing a global setting which would then result in the desired behavior.

**Problems**:

* differing enums. They could be translated at runtime.
* differing structs. They could be translated at runtime.

**Missing features**:

Things that MP has but SP lacks and vice-versa. A unified renderer would have these, they'd just not always be used.

* SP has Light Amplifying goggles
* SP has r_debugStyle
* SP has viewfog, presumably for LA goggles fog?