

(a)

```matlab
disp("same, opposite")
```

```matlabTextOutput
same, opposite
```


(b)

```matlab
earth_orbit_radius = 1.5e11;
mars_orbit_radius = 2.28e11;
major_axis = mars_orbit_radius + earth_orbit_radius;
semi_axis = major_axis/2;
sun_mass = 1.99e30;
G = 6.67408e-11;
period = 2*pi*semi_axis^(3/2) / sqrt(G*sun_mass);
seconds = period/2;
minutes = seconds/60;
hours = minutes/60;
days = hours/24
```

```matlabTextOutput
days = 259.2427
```


(c)

```matlab
mars_orbital_period = 687 * 24 * 60 * 60;
mars_orbital_angular_speed = 2*pi / mars_orbital_period;
syms theta
theta = solve(theta + seconds*mars_orbital_angular_speed == pi)
```
theta = 
 $\displaystyle \pi -\frac{5338994880084309}{2251799813685248}$
 

```matlab
double(rad2deg(theta))
```

```matlabTextOutput
ans = 44.1523
```

