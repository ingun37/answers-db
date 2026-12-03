
```matlab
function E = get_mechanical_energy(height)
  mars_radius = 3.39e6;
  mars_mass = 6.42e23;
  spacecraft_mass = 5000;
  G = 6.67408e-11;
  orbit_radius = mars_radius + height;
  v = sqrt(G*mars_mass/orbit_radius);
  K = 1/2 * spacecraft_mass * v^2;

  U = -G*mars_mass*spacecraft_mass/orbit_radius;
  
  E = K+U;
end
get_mechanical_energy(4000e3) - get_mechanical_energy(2000e3)
```

```matlabTextOutput
ans = 5.3785e+09
```

