
```matlab
function V = get_volume(r)
  V = 4/3*pi*r^3;
end
earth_radius = 6.37e6;
exoplanet_radius = earth_radius*2.3;
earth_mass = 5.97e24;
exoplanet_mass = earth_mass*7.9;

exoplanet_density = exoplanet_mass / get_volume(exoplanet_radius);
earth_density = earth_mass / get_volume(earth_radius);
density_ratio = exoplanet_density / earth_density
```

```matlabTextOutput
density_ratio = 0.6493
```

```matlab
G = 6.67408e-11;
gravity_acceleration = G*exoplanet_mass/exoplanet_radius^2
```

```matlabTextOutput
gravity_acceleration = 14.6642
```

