
```matlab
earth_radius = 6.37e6;
X_radius = earth_radius*(5/4);
function V = sphere_volume(r)
  V=4/3*pi*r^3;
end
X_volume = sphere_volume(X_radius);

syms X_density % density
X_mass = X_density * X_volume;

G = 6.67408e-11;
```

(a)

```matlab
earth_mass = 5.97e24;
earth_density = earth_mass / sphere_volume(earth_radius);
X_g = eval(subs(G * X_mass / X_radius ^2, X_density, earth_density))
```

```matlabTextOutput
X_g = 12.2743
```


(b)

```matlab
function g = acceleration(m,r)
  G = 6.67408e-11;
  g = G * m / r^2;
end

eval(solve(acceleration(X_mass, X_radius) == 9.8)) / earth_density
```

```matlabTextOutput
ans = 0.7984
```

