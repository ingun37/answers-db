
```matlab
true_weight = 915;
apparent_weight = 850;
mass = 943 / 9.8;
quarter_circumference = 18850e3;
circumference = quarter_circumference * 4;
planet_radius = quarter_circumference / (pi/2);
syms rotation_period
tangential_speed = circumference/rotation_period;
```

(a)

```matlab
eq = apparent_weight == true_weight - mass*tangential_speed^2/planet_radius;
rotation_period_in_seconds = eval(solve([eq, 0<rotation_period]));
rotation_period_in_hours = rotation_period_in_seconds / 60 / 60
```

```matlabTextOutput
rotation_period_in_hours = 7.3563
```


(b)

```matlab
function F = calc_gravity_force_mag(m0, m1, r)
  G = 6.67408e-11;
  F = G * m0 * m1 / r^2;
end
syms planet_mass
planet_mass = eval(solve(calc_gravity_force_mag(planet_mass, mass, planet_radius)==true_weight));
G = 6.67408e-11;
orbit_radius =  planet_radius + 2000e3;
orbit_period_seconds = 2*pi*orbit_radius^(3/2)/sqrt(G*planet_mass);
orbit_period_hours = orbit_period_seconds / 60 / 60 
```

```matlabTextOutput
orbit_period_hours = 2.4707
```

