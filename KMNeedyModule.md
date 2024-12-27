# KMNeedyModule

```cs
[DisallowMultipleComponent]
public class KMNeedyModule : MonoBehaviour
```

Component for needy modules on the bomb.

A module should have a [[KMSelectable]] component as well.

****

```cs
public float CountdownTime = 40f;
```

The number of seconds the player has to solve the needy when it's activated.

****

```cs
public float ResetDelayMin = 10.0f;
```

The minimum number of seconds before the needy module will reset.

****

```cs
public float ResetDelayMax = 40.0f;
```

The maximum number of seconds before the needy module will reset.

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

If set to `true`, the module will always spawn on the same side as the timer.

****

```cs
public bool WarnAtFiveSeconds = true;
```

If set to `true`, the module will make audio warnings when the countdown reaches 5 seconds.

****

```cs
public KMNeedyActivationEvent OnNeedyActivation;
```

Delegate fired when the needy activates.

Delegate signature: `delegate void KMNeedyActivationEvent()`

****

```cs
public KMNeedyDeactivationEvent OnNeedyDeactivation;
```

Delegate fired when the needy deactivates (usually when the bomb gets solved or explodes).

Delegate signature: `delegate void KMNeedyDeactivationEvent()`

****

```cs
public KMTimerExpiredEvent OnTimerExpired;
```

Delegate fired when the timer on the needy expires.

Delegate signature: `delegate void KMTimerExpiredEvent()`

****

```cs
public KMModuleActivateEvent OnActivate;
```

Delegate fired when every module on the bomb is spawned and the timer has started (and the lights turn on).

Delegate signature: `delegate void KMModuleActivateEvent()`

****

```cs
public void HandlePass()
```

Calling this will deactivate the needy.

****

```cs
public void HandleStrike()
```

Calling this will register a strike on the bomb.

****

```cs
public int GetRuleGenerationSeed()
```

Returns the random seed used to generate the rules for this game. Not currently used.

****

```cs
public void SetNeedyTimeRemaining(float newTime)
```

Changes the value of the countdown (seconds).

This will have no effect if the timer isn't active.

****

```cs
public float GetNeedyTimeRemaining()
```

Returns the number of seconds left on the countdown.
