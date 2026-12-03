
```matlab
syms G m_E R_E h m v
potential_energy_at_h = -G*m_E * m / (R_E + h);
potential_energy_at_surface = -G*m_E * m / R_E;
energy_diff = potential_energy_at_h - potential_energy_at_surface;

solutions = solve(1/2*m*v^2 == energy_diff, v);
combine(solutions(1), IgnoreAnalyticConstraints=true)
```
ans = 
 $\displaystyle \sqrt{\frac{2\,G\,h\,m_E }{R_E \,{\left(R_E +h\right)}}}$
 
