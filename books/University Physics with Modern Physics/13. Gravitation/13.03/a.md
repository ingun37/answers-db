
```matlab
function F = gravitational_pull(m0, m1, r)
  G = 6.67408e-11;
  F = G*m0*m1/(r^2);
end

m0 = 65;
m1 = 72;
distance = 20;
gravity = gravitational_pull(m0, m1, distance);

a0 = gravity / 65
```

```matlabTextOutput
a0 = 1.2013e-11
```

```matlab
a1 = gravity / 72
```

```matlabTextOutput
a1 = 1.0845e-11
```

```matlab

function d = travel_dist(a,t)
  d = 0.5 * a * t^2;
end

syms t
eq0 = travel_dist(a0, t) + travel_dist(a1, t) == 20;
eq1 = t > 0;
t0 = eval(solve([eq0, eq1], t));
t0_in_days = t0 / 60 / 60 / 24
```

```matlabTextOutput
t0_in_days = 15.3105
```

