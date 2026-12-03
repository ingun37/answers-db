
```matlab
function F = gravity(m0, m1, r)
  G = 6.67408e-11;
  F = G*m0*m1/(r^2);
end

human_mass = 70;
moon_mass = 7.35e22;
distance = 378000e3;
```

(a)

```matlab
F_moon = gravity(human_mass, moon_mass, distance)
```

```matlabTextOutput
F_moon = 0.0024
```

```matlab
F_earth = 9.8 * human_mass;

F_moon / F_earth
```

```matlabTextOutput
ans = 3.5032e-06
```

