
```matlab
function A = calc_acceleration_due_to_gravity(planet_mass, planet_radius)
  G = 6.67408e-11;
  A = G * planet_mass / planet_radius^2;
end

function A = calc_acceleration(time, distance)
  syms a
  A = solve(1/2 * a * time^2 == distance);
  A = double(A);
end

acceleration = calc_acceleration(0.48, 1.9);

syms planet_mass
planet_radius = 8.6e7;
double(solve(calc_acceleration_due_to_gravity(planet_mass, planet_radius) == acceleration))
```

```matlabTextOutput
ans = 1.8277e+27
```

