
```matlab
function F = calc_gravity_force_mag(m0, m1, r)
  G = 6.67408e-11;
  F = G * m0 * m1 / r^2;
end
mass_A = 1;
mass_B = 2;
mass_C = 1;

pos_A = [0;0.5];
pos_B = [0.5;0.5];
pos_C = [0.5;0];

function F = calc_gravity_force_vec(mass, pos)
  distance = norm(pos);
  F = calc_gravity_force_mag(0.0150, mass, distance) * pos/distance;
end

```

(a)

```matlab
F = calc_gravity_force_vec(mass_A, pos_A) + ...
    calc_gravity_force_vec(mass_B, pos_B) + ...
    calc_gravity_force_vec(mass_C, pos_C);
magnitude = norm(F)
```

```matlabTextOutput
magnitude = 9.6676e-12
```

```matlab
direction = F/magnitude
```

```matlabTextOutput
direction = 2x1
    0.7071
    0.7071

```


(b)

```matlab
function U = calc_potential_energy(particle_pos, sphere_pos, sphere_mass)
  G = 6.67408e-11;
  particle_mass = 0.0150;
  U = -G*particle_mass*sphere_mass/norm(particle_pos - sphere_pos);
end

radian = 5/4*pi;
initial_particle_pos = 300 * [cos(radian);sin(radian)];
initial_potential_energy = calc_potential_energy(initial_particle_pos, pos_A, mass_A) + ...
                           calc_potential_energy(initial_particle_pos, pos_B, mass_B) + ...
                           calc_potential_energy(initial_particle_pos, pos_C, mass_C);
origin_pos = [0;0];
potential_energy_at_origin = calc_potential_energy(origin_pos, pos_A, mass_A) + ...
                             calc_potential_energy(origin_pos, pos_B, mass_B) + ...
                             calc_potential_energy(origin_pos, pos_C, mass_C);

particle_mass = 0.0150;

syms speed_at_origin

solutions = solve(0.5*particle_mass*speed_at_origin^2 == abs(potential_energy_at_origin - initial_potential_energy));
eval(solutions(2))
```

```matlabTextOutput
ans = 3.0161e-05
```

