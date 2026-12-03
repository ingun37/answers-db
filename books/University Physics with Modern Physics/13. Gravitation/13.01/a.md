
```matlab
function F = gravitational_pull(m0, m1, r)
  G = 6.67408e-11;
  F = G*m0*m1/(r^2);
end

earth_mass = 5.97e24; %kg
earth_orbit_radius = 1.50e11; %m
moon_mass = 7.35e22;
moon_orbit_radius = 3.84e8;
sun_mass = 1.99e30;

pull_sun_moon = gravitational_pull(sun_mass,moon_mass,earth_orbit_radius);
pull_earth_moon = gravitational_pull(earth_mass, moon_mass, moon_orbit_radius);
ratio = pull_sun_moon / pull_earth_moon
```

```matlabTextOutput
ratio = 2.1845
```

