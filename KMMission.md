# KMMission

```cs
public class KMMission : ScriptableObject
```

Represents a mission

This class is a [ScriptableObject](https://docs.unity3d.com/2017.4/Documentation/Manual/class-ScriptableObject.html), to create an instance of it, use [ScriptableObject.CreateInstance](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/ScriptableObject.CreateInstance.html)!

****

```cs
public string ID { get; }
```

The ID of the mission

****

```cs
public String DisplayName = String.Empty;
```

The name of the mission

****

```cs
public String Description = String.Empty;
```

A short description of the mission

****

```cs
public KMGeneratorSetting GeneratorSetting = new KMGeneratorSetting();
```

The generation settings of the mission

****

```cs
public bool PacingEventsEnabled = false;
```

Indicates whether pacing events should be enabled or not.
