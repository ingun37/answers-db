
```matlab
function v = orbital_speed(planet_mass, orbit_radius)
  G = 6.67408e-11;
  v = sqrt(G * planet_mass / orbit_radius);
end

syms planet_mass
planet_radius = 4.48e6;
planet_mass = double(solve(4900 == orbital_speed(planet_mass, planet_radius + 630e3)));

function A = calc_acceleration_due_to_gravity(planet_mass, planet_radius)
  G = 6.67408e-11;
  A = G * planet_mass / planet_radius^2;
end

surface_gravity_acceleration = calc_acceleration_due_to_gravity(planet_mass, planet_radius);

function X = calc_traveled_distance_x(speed, angle, gravity_acceleration)
  X = speed ^ 2 * sin(2*angle) / gravity_acceleration;
end

calc_traveled_distance_x(12.6, 30.8/180*pi, surface_gravity_acceleration)
```

```matlabTextOutput
ans = 22.8451
```

