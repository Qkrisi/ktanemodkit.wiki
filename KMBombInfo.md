# KMBombInfo

```cs
[DisallowMultipleComponent]
public class KMBombInfo : MonoBehaviour
```

Can be used to query information about the bomb. (widgets, modules, time, etc.)

There are extension methods in [[KMBombInfoExtensions]].

****

```cs
public float GetTime()
```

Get the time remaining on the bomb, in seconds.

****

```cs
public string GetFormattedTime()
```

Get the text currently displayed on the bomb's timer.

****

```cs
public int GetStrikes()
```

Get the number of strikes issued on the bomb.

****

```cs
public List<string> GetModuleNames()
```

Get a list of module names on the bomb.

****

```cs
public List<string> GetSolvableModuleNames()
```

Get a list of all solvable (non-needy) module names on the bomb.

****

```cs
public List<string> GetSolvedModuleNames()
```

Get a list of the names of the already solved modules.

****

```cs
public List<string> GetModuleIDs()
```

Get a list of Module IDs on the bomb.

****

```cs
public List<string> GetSolvableModuleIDs()
```

Get a list of all solvable (non-needy) IDs on the bomb.

****

```cs
public List<string> GetSolvedModuleIDs()
```

Get a list of the IDs of the already solved modules.

****

```cs
public List<string> QueryWidgets(string queryKey, string queryInfo)
```

Get a list of all widgets that match the specified queryKey.

`queryInfo` is a string that is passed to the widget to get the result based on that info (not used by most of the widgets).

****

```cs
public static string QUERYKEY_GET_SERIAL_NUMBER;
```

Query key of the Serial Number widget

***

```cs
public static string QUERYKEY_GET_BATTERIES;
```

Query key of the Batteries widget

***

```cs
public static string QUERYKEY_GET_INDICATOR;
```

Query key of the Indicator widget

***

```cs
public static string QUERYKEY_GET_PORTS;
```

Query key of the Ports widget

****

```cs
public KMBombSolvedDelegate OnBombSolved;
```

Fired when the bomb is defused.

Delegate signature: `delegate void KMBombSolvedDelegate()`

****

```cs
public KMBombSolvedDelegate OnBombExploded;
```

Fired when the bomb explodes.

Delegate signature: `delegate void KMBombExplodedDelegate()`
