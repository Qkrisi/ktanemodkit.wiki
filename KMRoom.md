# KMRoom

```cs
public abstract class KMRoom : MonoBehaviour
```

Superclass for room components ([[KMGameplayRoom]] and [[KMSetupRoom]])

****

```cs
public Transform BombSpawnPosition;
```

Transform to spawn the bomb at.

****

```cs
public Transform PlayerSpawnPosition;
```

Transform to spawn the player (camera) at.

****

```cs
public Transform DossierSpawn;
```

Transform to spawn the Menu dossier at.

****

```cs
public GameObject CameraAnimator;
```

The Animator used to move the camera from object to object when not using VR (for example, when switching holdables).

****

```cs
public bool UseModQualitySettings = true;
```

When set to `true`, realtime shadows at high quality will be enabled.

****

```cs
public List<KMHoldableSpawnPoint> HoldableSpawnPoints;
```

A list of transforms where mod holdables can be spawned.
