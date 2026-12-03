
```matlab
sun_mass = 1.99e30;
rho_cancri_mass = sun_mass * 0.85;
earth_orbit_radius = 1.50e11;
planet_orbit_radius = earth_orbit_radius*0.11;

function v = orbital_speed(m_planet, r)
  G = 6.67408e-11;
  v = sqrt(G*m_planet/r);
end
```

(a)

```matlab
speed = orbital_speed(rho_cancri_mass, planet_orbit_radius)
```

```matlabTextOutput
speed = 8.2716e+04
```


(b)

```matlab
period_in_seconds = 2*pi*planet_orbit_radius / speed;
period_in_days = period_in_seconds / 60 / 60 / 24
```

```matlabTextOutput
period_in_days = 14.5064
```

