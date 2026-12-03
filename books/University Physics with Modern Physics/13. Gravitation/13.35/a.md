
```matlab
r_A = 4;
m_A = 20;
r_B = 6;
m_B = 40;

point_mass = 0.0200;

function F = gravity_force(m0, m1, r)
  G = 6.67408e-11;
  F = G * m0 * m1 / r^2;
end
```

(a)

```matlab
0
```

```matlabTextOutput
ans = 0
```


(b)

```matlab
gravity_force(point_mass, m_A, 5)
```

```matlabTextOutput
ans = 1.0679e-12
```


(c)

```matlab
gravity_force(point_mass, m_A, 8) + gravity_force(point_mass, m_B, 8)
```

```matlabTextOutput
ans = 1.2514e-12
```

