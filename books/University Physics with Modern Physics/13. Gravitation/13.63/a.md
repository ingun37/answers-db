
```matlab
function w = gravitational_force(massA, massB, distance)
  syms G
  w = G * massA * massB / distance^2;
end
```

(a)

```matlab
syms M R
gravitational_force_on_each_other = gravitational_force(M, M, R*2)
```
gravitational_force_on_each_other = 
 $\displaystyle \frac{G\,M^2 }{4\,R^2 }$
 

(b)

```matlab
syms G v
solutions = solve(gravitational_force_on_each_other == M * v^2 / R, v);
orbital_speed = combine(solutions(2), IgnoreAnalyticConstraints=true)
```
orbital_speed = 
 $\displaystyle \frac{\sqrt{\frac{G\,M}{R}}}{2}$
 

```matlab
period = combine(2*R*pi/orbital_speed, IgnoreAnalyticConstraints=true)
```
period = 
 $\displaystyle 4\,\pi \,R\,\sqrt{\frac{R}{G\,M}}$
 

(c)


```matlab
syms escape_velocity
kinetic_energy = 1/2 * M * escape_velocity^2;
potential_energy = int(gravitational_force_on_each_other, R);
solutions = solve(kinetic_energy + potential_energy == 0, escape_velocity);
escape_velocity = solutions(1);
1/2 * M * escape_velocity^2
```
ans = 
 $\displaystyle \frac{G\,M^2 }{4\,R}$
 
