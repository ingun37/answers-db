
```matlab
function F = gravity_force(m0, m1, r)
  G = 6.67408e-11;
  F = G * m0 * m1 / r^2;
end

A_mass = 1000;
A_radius = 5;

B_mass = 2;
```

(a)

```matlab
over_5 = @(x) gravity_force(A_mass, B_mass, x);
over_5(5.01) % (i)
```

```matlabTextOutput
ans = 5.3180e-09
```

```matlab
less_5 = @(x) gravity_force(A_mass * (x/A_radius)^3, B_mass, x);
less_5(2.5)
```

```matlabTextOutput
ans = 2.6696e-09
```


(b)

```matlab
x_over_5 = 5:0.01:42;
y_over_5 = arrayfun(over_5, x_over_5);
x_less_5 = 0:0.01:5;
y_less_5 = arrayfun(less_5, x_less_5);
plot(x_over_5, y_over_5, x_less_5, y_less_5)
```

![figure_0.png](./a_media/figure_0.png)
