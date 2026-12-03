
```matlab
function A = calc_acceleration_due_to_gravity(planet_mass, planet_radius)
  syms G
  A = G * planet_mass / planet_radius^2;
end

syms M R

function A = calc_spherical_area(radius)
  A = 4 * pi * radius^2;
end

flux = calc_acceleration_due_to_gravity(M, R) * calc_spherical_area(R)
```
flux = 
 $\displaystyle 4\,\pi \,G\,M$
 

```matlab

disp("It does not depend on the radius")
```

```matlabTextOutput
It does not depend on the radius
```

