
```matlab
function U = gravitational_potential_energy(m_planet, m_object, r)
  G = 6.67408e-11;
  U = -G*m_planet*m_object/r;
end

function v = orbital_speed(m_planet, r)
  G = 6.67408e-11;
  v = sqrt(G*m_planet/r);
end

syms planet_mass

planet_radius = 9e6;
satellite_mass_A = 68;
orbit_radius_A = 7e7;
orbit_speed_A = 4800;

K_A = 1/2 * satellite_mass_A * orbit_speed_A^2;
U_A = -2*K_A;

planet_mass = solve(gravitational_potential_energy(planet_mass, satellite_mass_A, orbit_radius_A) == U_A);

satellite_mass_B=84;
orbit_radius_B=3e7;

orbit_speed_B = eval(sqrt(G*planet_mass/orbit_radius_B))
```

```matlabTextOutput
orbit_speed_B = 7.3321e+03
```

