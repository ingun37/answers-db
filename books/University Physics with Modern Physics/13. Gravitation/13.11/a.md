
```matlab
mass_earth = 5.97e24;
radius_earth = 6.37e6;
G = 6.67408e-11;
syms h

eq = G*mass_earth/(radius_earth+h)^2 == 0.98;
eval(solve([eq, 0<h]))
```

```matlabTextOutput
ans = 1.3794e+07
```

