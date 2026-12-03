
```matlab
earth_radius = 6.37e6;
titania_radius = earth_radius/8;
earth_mass = 5.97e24;
titania_mass = earth_mass/1700;
G = 6.67408e-11;
```

(a)

```matlab
g_titania = G*titania_mass/(titania_radius^2)
```

```matlabTextOutput
g_titania = 0.3697
```


(b)

```matlab
function V = sphere_volume(r)
  V=4/3*pi*r^3;
end

density = titania_mass / sphere_volume(titania_radius)
```

```matlabTextOutput
density = 1.6607e+03
```

