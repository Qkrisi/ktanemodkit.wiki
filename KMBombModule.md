# KMBombModule

```cs
[DisallowMultipleComponent]
public class KMBombModule : MonoBehaviour
```

Component for solvable modules on the bomb.

A module should have a [[KMSelectable]] component as well.

****

```cs
public string ModuleType;
```

ID of the module

****

```cs
public string ModuleDisplayName;
```

Name of the module

****

```cs
public bool RequiresTimerVisibility;
```

If it's set to `true`, the module will only appear on the same side of the bomb as the timer.

****

```cs
public KMModuleActivateEvent OnActivate;
```

Delegate that is fired when every module on the bomb is spawned and the timer has started (and the lights turn on).

Delegate signature: `delegate void KMModuleActivateEvent()`

****

```cs
public void HandlePass()
```

Calling this will mark the module as solved.

****

```cs
public void HandleStrike()
```

Calling this will issue a strike.

****

```cs
public int GetRuleGenerationSeed()
```

**Obsolete:** Not used by the game. To implement rule seed, use [KMRuleSeedable](https://github.com/Qkrisi/ktanemodkit/wiki/KMRuleSeedable) instead.

~~Returns the random seed used to generate the rules for the game.~~
