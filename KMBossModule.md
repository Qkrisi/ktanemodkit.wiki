# KMBossModule

```cs
public class KMBossModule : MonoBehaviour
```

A boss module is most of the time a module, that changes every time another (non-ignored) module gets solved and requires an input based on these changes, when every other (non-ignored) module is solved.

This component is used to handle module ignore lists. On these lists there are modules that the boss module doesn't require to be solved and doesn't change when they are solved.

****

```cs
public string[] GetIgnoredModules(KMBombModule module, string[] @default = null)
public string[] GetIgnoredModules(string moduleDisplayName, string[] @default = null)
```

Returns an array of module names that should be ignored.

If there's internet connection and the [Boss Module Manager](https://steamcommunity.com/workshop/filedetails/?id=1669095833) mod is enabled, it will return the ignore list set on the [Repository of Manual Pages](https://ktane.timwi.de).

Otherwise, it will return the specified `@default` array if it's not `null`, otherwise an empty array.
