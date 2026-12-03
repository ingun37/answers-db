
```matlab
period = 86400; % a day in seconds
G = 6.67408e-11;
earth_mass = 5.97e24;
syms orbit_radius
orbit_radius = eval(solve(period == 2 * pi * (orbit_radius^(3/2)) / sqrt(G*earth_mass)));
earth_radius = 6.37e6;
orbit_radius - earth_radius
```

```matlabTextOutput
ans = 3.5866e+07
```

