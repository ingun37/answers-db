
```matlab
gravity_acceleration = 11.2;
neptune_mass = 1.02e26;
neptune_radius = 2.46e7; % in meters
period=16 * 60 * 60;%in seconds
object_mass = 3;

function F = gravity_force(m0, m1, r)
  G = 6.67408e-11;
  F = G * m0 * m1 / r^2;
end
```

(a)

```matlab
true_weight = gravity_force(neptune_mass, object_mass, neptune_radius)
```

```matlabTextOutput
true_weight = 33.7476
```


(b)

```matlab
object_speed = 2*pi*neptune_radius/ period;
centripedal_acceleration = (object_speed^2) / neptune_radius;
apparent_weight = true_weight - object_mass*centripedal_acceleration
```

```matlabTextOutput
apparent_weight = 32.8694
```

