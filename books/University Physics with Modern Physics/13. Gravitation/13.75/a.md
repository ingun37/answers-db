
```matlab
syms G r m_E m R_E r

F_g = G*m_E*m*r/R_E^3
```
F_g = 
 $\displaystyle \frac{G\,m\,m_E \,r}{{R_E }^3 }$
 

(a)

```matlab
U = int(F_g, r)
```
U = 
 $\displaystyle \frac{G\,m\,m_E \,r^2 }{2\,{R_E }^3 }$
 

(b)

```matlab
syms v positive
earth_radius = 6.37e6;
double(solve(1/2 * m * v^2 == subs(U, [r G R_E m_E], [earth_radius 6.67408e-11 earth_radius 5.97e24]), v))
```

```matlabTextOutput
ans = 7.9088e+03
```

