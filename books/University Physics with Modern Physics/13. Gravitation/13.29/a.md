
```matlab
diameter = 12e3;
radius = diameter/2;
mass = 1.5e15;

function v = orbital_speed(m_planet, r)
  G = 6.67408e-11;
  v = sqrt(G*m_planet/r);
end
```

(a)

```matlab
speed = orbital_speed(mass, radius)
```

```matlabTextOutput
speed = 4.0848
```


(b)

```matlab
seconds = 2*pi*radius/speed;
hours = seconds/60/60
```

```matlabTextOutput
hours = 2.5637
```

