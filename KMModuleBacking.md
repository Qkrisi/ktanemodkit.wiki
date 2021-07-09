# KMModuleBacking

```cs
[DisallowMultipleComponent]
public class KMModuleBacking : MonoBehaviour
```

Visual models of the foam behind modules. Modules that have holes or recesses can have parts of this visible.

****

```cs
public GameObject BackingDeep;
```

A gameobject to use if `RequiresDeepBacking` is true.

****

```cs
public GameObject BackingNormal;
```

A gameobject to use if `RequiresDeepBacking` is false.
