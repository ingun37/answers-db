
```matlab
diameter = 300e3;
density = 2500;

radius = diameter/2;
volume = 4/3*pi*radius^3;
G = 6.67408e-11;
sqrt(2*G*density*volume/radius)
```

```matlabTextOutput
ans = 177.3439
```

