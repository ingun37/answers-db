
```matlab
function U = get_potential_energy(distance)
  syms comet_mass
  G = 6.67408e-11;
  sun_mass = 1.99e30;
  U = -G*sun_mass*comet_mass/distance;
end

function K = get_kinetic_energy(speed)
  syms comet_mass
  K = 1/2 * comet_mass * speed ^2;
end

syms speed
answers = solve(get_potential_energy(2.5e11) + get_kinetic_energy(2e4) == get_potential_energy(5e10) + get_kinetic_energy(speed), speed);
answer = answers(2)
```
answer = 
 $\displaystyle \frac{8\,\sqrt{17738548828125002}}{15625}$
 

```matlab
double(answer)
```

```matlabTextOutput
ans = 6.8191e+04
```

