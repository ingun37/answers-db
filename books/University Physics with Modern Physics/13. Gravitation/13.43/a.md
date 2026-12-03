
```matlab

ring_radius = 15/2 * 9.461e15; % in meter
orbital_speed = 200e3; % in meter/second
syms m % mass of the black hole
G = 6.67408e-11;
sun_mass = 1.99e30;
```

(a)

```matlab
mass_in_kilograms = eval(solve(orbital_speed == sqrt(G*m/ring_radius)))
```

```matlabTextOutput
mass_in_kilograms = 4.2527e+37
```

```matlab
mass_in_solarmass = mass_in_kilograms / sun_mass
```

```matlabTextOutput
mass_in_solarmass = 2.1370e+07
```


(b)

```matlab
disp('no')
```

```matlabTextOutput
no
```


(c)

```matlab
function Rs = calc_schwarzschild_radius(blackhole_mass)
  G = 6.67408e-11;
  c = 2.99792458e8;
  Rs = 2 * G * blackhole_mass / (c^2);
end
schwarzschild_radius = calc_schwarzschild_radius(mass_in_kilograms)
```

```matlabTextOutput
schwarzschild_radius = 6.3161e+10
```

```matlab
earth_orbit_radius = 1.5e11;
disp(schwarzschild_radius < earth_orbit_radius)
```

```matlabTextOutput
   1
```

