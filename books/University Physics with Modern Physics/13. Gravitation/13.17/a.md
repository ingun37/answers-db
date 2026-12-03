
```matlab
function v = escape_speed(m, r)
  G = 6.67408e-11;
  v = sqrt(2*G*m/r);
end
```

(a)

```matlab
mars_radius = 3.39e6;
mars_mass = 6.42e23;
escape_speed(mars_mass, mars_radius)
```

```matlabTextOutput
ans = 5.0278e+03
```


(b)

```matlab
jupiter_radius = 6.99e7;
jupiter_mass = 1.90e27;
escape_speed(jupiter_mass, jupiter_radius)
```

```matlabTextOutput
ans = 6.0235e+04
```


(c)

