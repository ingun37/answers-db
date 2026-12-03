
```matlab
earth_radius = 6.37e6;
perihelion = earth_radius + 400e3;
aphelion = earth_radius + 4000e3;
semi_major_axis = (perihelion + aphelion)/2;
earth_mass = 5.97e24;
G = 6.67408e-11;
```

(a)

```matlab
period = 2*pi*semi_major_axis^(3/2)/sqrt(G*earth_mass)
```

```matlabTextOutput
period = 7.8971e+03
```


(b)

```matlab
syms ratio speed_at_aphelion positive
function L = get_angular_momentum(r,v)
  L = cross([r;0],[v;0]);
  L = L(3);
end
r0 = [-perihelion;0];
v0 = [0;-speed_at_aphelion * ratio];

r1 = [aphelion;0];
v1 = [0;speed_at_aphelion];

eq = get_angular_momentum(r0, v0) == get_angular_momentum(r1, v1);
ratio = double(solve(eq, ratio))
```

```matlabTextOutput
ratio = 1.5318
```


(c)

```matlab
function K = get_kinetic_energy(v)
  syms spacecraft_mass
  K = 1/2 * spacecraft_mass * v^2;
end

function U = get_potential_energy(distance_from_earth_center)
  syms spacecraft_mass
  G = 6.67408e-11;
  earth_mass = 5.97e24;
  U = -G*spacecraft_mass*earth_mass/distance_from_earth_center;
end

aphelion_potential_energy = get_potential_energy(aphelion);
aphelion_mechanic_energy = get_kinetic_energy(speed_at_aphelion) + aphelion_potential_energy;
perihelion_potential_energy = get_potential_energy(perihelion);
perihelion_mechanic_energy = get_kinetic_energy(speed_at_aphelion*ratio) + perihelion_potential_energy;

speed_at_aphelion = double(solve(aphelion_mechanic_energy == perihelion_mechanic_energy, speed_at_aphelion))
```

```matlabTextOutput
speed_at_aphelion = 5.5093e+03
```

```matlab
speed_at_perihelion = speed_at_aphelion * ratio
```

```matlabTextOutput
speed_at_perihelion = 8.4389e+03
```


(d)

```matlab
syms escape_velocity_at_perihelion escape_velocity_at_aphelion positive
escape_velocity_at_perihelion = double(solve(perihelion_potential_energy + get_kinetic_energy(escape_velocity_at_perihelion) == 0, escape_velocity_at_perihelion));
required_increase_in_perihelion_speed = escape_velocity_at_perihelion - speed_at_perihelion
```

```matlabTextOutput
required_increase_in_perihelion_speed = 2.4104e+03
```

```matlab

escape_velocity_at_aphelion = double(solve(aphelion_potential_energy + get_kinetic_energy(escape_velocity_at_aphelion) == 0, escape_velocity_at_aphelion));
required_increase_in_aphelion_speed = escape_velocity_at_aphelion - speed_at_aphelion
```

```matlabTextOutput
required_increase_in_aphelion_speed = 3.2568e+03
```


