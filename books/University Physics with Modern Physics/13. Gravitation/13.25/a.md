
```matlab
function v = orbital_speed(m_planet, r)
  G = 6.67408e-11;
  v = sqrt(G*m_planet/r);
end

earth_radius = 6.37e6;
earth_mass = 5.97e24;

total_radius = earth_radius + 890e3;
```

(a)

```matlab
v = orbital_speed(earth_mass, total_radius)
```

```matlabTextOutput
v = 7.4082e+03
```


(b)

```matlab
seconds = 2*pi*total_radius/v;
hours = seconds/60/60
```

```matlabTextOutput
hours = 1.7104
```

