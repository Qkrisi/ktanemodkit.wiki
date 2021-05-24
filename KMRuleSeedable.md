# KMRuleSeedable

```cs
public class KMRuleSeedable : MonoBehaviour
```

Rule-seeding allows modules to have different rules when using a rule seed with the [Rule Seed Modifier](https://steamcommunity.com/sharedfiles/filedetails/?id=2037350348) mod.

****

```cs
public MonoRandom GetRNG()
```

Get a `MonoRandom` object based on the rule seed.

****

```cs
[SerializeField]
private int _seed = 1;
```

(Unity Editor / TestHarness only) Indicates the rule seed in use.

## MonoRandom

`public class MonoRandom`

An object with randomization methods used for rule-seeding. (Outside of `KMRuleSeedable`)

****

```cs
public MonoRandom(int seed)
public MonoRandom()
```

Initialies a new instance of `MonoRandom` using the specified `seed` or using a default seed value depending on the current time.

****

```cs
protected virtual double Sample()
```

Returns a random number between 0.0 and 1.0.

****

```cs
public T ShuffleFisherYates<T>(T list) where T : IList
```

Brings an array into random order using the [Fisher-Yates shuffle](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle).

This is an inplace algorithm, i.e. the input array is modified.

****

```cs
public virtual int Next()
```

Returns a nonnegative random number.

****

```cs
public virtual int Next(int maxValue)
```

Returns a nonnegative random number less than the specified maximum.

****

```cs
public virtual int Next(int minValue, int maxValue)
```

Returns a random number within a specified range. (`minValue` ≤ n < `maxValue`)


****

```cs
public virtual void NextBytes(byte[] buffer)
```

Fills the elements of a specified array of bytes with random numbers.

****

```cs
public virtual double NextDouble()
```

Returns a random number between 0.0 and 1.0.

****

```cs
public int Seed { get; private set; }
```

The specified seed
