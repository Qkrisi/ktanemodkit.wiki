# KMMissionTableOfContents

```cs
public class KMMissionTableOfContents : ScriptableObject
```

Represents a table of contents in the bomb binder.

This class is a [ScriptableObject](https://docs.unity3d.com/Manual/class-ScriptableObject.html), to create an instance of it, use [ScriptableObject.CreateInstance](https://docs.unity3d.com/ScriptReference/ScriptableObject.CreateInstance.html)!

****

```cs
public string Title;
```

The name of the table of contents

****

```cs
public List<Section> Sections;
```

An ordered list of sections to include in the bomb binder


## Other types

```cs
[Serializable]
public struct Section
```

Describes a list of missions along with an appropriate header.

### Fields

```cs
public string Title;
```

The section header used in the bomb binder.

****

```cs
public List<string> MissionIDs;
```

The specified Mission IDs will be included in the section.
