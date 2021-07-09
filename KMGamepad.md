# KMGamepad

```cs
[DisallowMultipleComponent]
public class KMGamepad : MonoBehaviour
```

Used to handle gamepad inputs.

****

```cs
public float GetAxisValue(AxisEnum axis, int controller = 0)
```

Gets the specified axis value.

****

```cs
public bool GetButtonDown(ButtonEnum button, int controller = 0)
```

Gets whether a specified button received a buttondown event this frame.

****

```cs
public bool GetButtonUp(ButtonEnum button, int controller = 0)
```

Gets whether a specified button received a buttonup event this frame.

## Enumerations

```cs
public enum ButtonEnum
```

Enumeration of gamepad buttons using XBox gamepad naming conventions

Values: `A`, `B`, `X`, `Y`, `LB`, `RB`, `START`, `LEFT`, `RIGHT`, `UP`, `DOWN`

****

```cs
public enum AxisEnum
```

Enumeration of gamepad axes using XBox gamepad naming conventions

Values: `LEFT_X`, `LEFT_Y`, `RIGHT_X`, `RIGHT_Y`, `LT`, `RT`
