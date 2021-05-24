# ReflectionHelper

Namespace: `KModkit`

```cs
public static class ReflectionHelper
```

Provides functions and fields that can help with [reflection](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/reflection).

****

```cs
public static readonly BindingFlags AllFlags;
```

Flags that work for any access level.

****

```cs
public const string GameAssembly;
```

Holds the name of the game's internal assembly.

****

```cs
public static Type FindType(string fullName, string assemblyName = null)
```

Find a type with the given [full name](https://docs.microsoft.com/en-us/dotnet/api/system.type.fullname?view=net-5.0), in the given `assemblyName` if specified, otherwise in any assembly.

Will return `null` if the type couldn't be found.

****

```cs
public static Type FindGameType(string fullName)
```

Find a type in the internal assembly of KTaNE.

****

```cs
public static IEnumerable<Type> GetSafeTypes(this Assembly assembly)
```

Gets all the types from an `assembly`, handling [ReflectionTypeLoadException](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.reflectiontypeloadexception?view=net-5.0).
