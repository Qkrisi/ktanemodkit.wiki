# Easing

```cs
public static class Easing
```

Easings let you change the acceleration and deceleration of an animation transition.

****

`In` - Animations start slowly, then finish quickly.

`Out` - Animations start quickly, then slow towards the end.

`InOut` - Animations start and end slowly, but move quickly in the middle.

****

```cs
public static float InQuad(float time, float start, float end, float duration)
public static float OutQuad(float time, float start, float end, float duration)
public static float InOutQuad(float time, float start, float end, float duration)
```

![img](https://latex.codecogs.com/svg.image?\LARGE&space;\begin{matrix}\text{InQuad:&space;}&space;y&space;=&space;\frac{\Delta&space;t*t_c^2}{t^2}&plus;t_0&space;\\\text{OutQuad:&space;}&space;y&space;=&space;\frac{\Delta&space;t(t_c^2-2t_c)}{t^2}&plus;t_0&space;\\\text{InOutQuad:&space;}&space;y&space;=&space;\left\{\begin{matrix}\frac{2*\Delta&space;t*t_c^2}{t^2}&plus;t_0\text{,&space;if&space;}&space;\frac{2t_c}d&space;<&space;1&space;\\\frac{\Delta&space;t(4t_c(t_c-t-1)-t^2&plus;2t&plus;1)}{2t^2}&plus;t_0&space;\text{,&space;Otherwise}\end{matrix}\right.\end{matrix})


Quadratic function

****

```cs
public static float InCubic(float time, float start, float end, float duration)
public static float OutCubic(float time, float start, float end, float duration)
public static float InOutCubic(float time, float start, float end, float duration)
```

Cubic function

****

```cs
public static float InQuart(float time, float start, float end, float duration)
public static float OutQuart(float time, float start, float end, float duration)
public static float InOutQuart(float time, float start, float end, float duration)
```

Quartic function

****

```cs
public static float InQuint(float time, float start, float end, float duration)
public static float OutQuint(float time, float start, float end, float duration)
public static float InOutQuint(float time, float start, float end, float duration)
```

Quintic function

****

```cs
public static float InSine(float time, float start, float end, float duration)
public static float OutSine(float time, float start, float end, float duration)
public static float InOutSine(float time, float start, float end, float duration)
```

Sinusoidal funciton

****

```cs
public static float InExpo(float time, float start, float end, float duration)
public static float OutExpo(float time, float start, float end, float duration)
public static float InOutExpo(float time, float start, float end, float duration)
```

Exponential function

****

```cs
public static float InCirc(float time, float start, float end, float duration)
public static float OutCirc(float time, float start, float end, float duration)
public static float InOutCirc(float time, float start, float end, float duration)
```

Circular function
