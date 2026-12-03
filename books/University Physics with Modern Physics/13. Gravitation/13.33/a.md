
```matlab
function T = elliptical_period(semi_major_axis, planet_mass)
  G = 6.67408e-11;
  T = 2 * pi * semi_major_axis^(3/2) / sqrt(G*planet_mass);
end
```

(a)

```matlab
semi_major_axis = 5.91e12;
sun_mass = 1.99e30;
pluto_orbital_period_in_sec = elliptical_period(semi_major_axis, sun_mass);
pluto_orbital_period_in_earth_years = pluto_orbital_period_in_sec / 60 / 60 / 24 / 365
```

```matlabTextOutput
pluto_orbital_period_in_earth_years = 248.3889
```


(b)

```matlab
eccentricity=0.249;
farthest = semi_major_axis + semi_major_axis*eccentricity
```

```matlabTextOutput
farthest = 7.3816e+12
```

```matlab
closest = semi_major_axis - semi_major_axis*eccentricity 
```

```matlabTextOutput
closest = 4.4384e+12
```

