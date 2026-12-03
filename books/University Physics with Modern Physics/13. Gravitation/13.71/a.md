
```matlab
function rho = get_density(x)
  center_density = 15e3;
  surface_density = 2e3;
  radius = 6.37e6;
  f = x/radius;
  rho = surface_density*f + center_density*(1-f);
end
function A = get_sphere_surface_area(x)
  A = 4*pi*x^2;
end
radius = 6.37e6;
syms x
mass = int(get_density(x)*get_sphere_surface_area(x), 0, radius)
```
mass = 
 $\displaystyle 1809323971000000000000000\,\pi $
 

```matlab
G = 6.67408e-11;
gravity_acceleration = double(G*mass/radius^2)
```

```matlabTextOutput
gravity_acceleration = 9.3493
```

