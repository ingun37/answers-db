
```matlab
%taken from p39.mlx
syms G M m x a r positive
F_ring = (G*M*m*x)/(r^2 + x^2)^sym(3/2);
F_disc = int(F_ring * 2*r*pi / a^2 / pi, r, a, 0)
```
F_disc = 
 $\displaystyle \frac{2\,G\,M\,m\,x\,{\left(\frac{1}{\sqrt{a^2 +x^2 }}-\frac{1}{x}\right)}}{a^2 }$
 
ans = 
 $\displaystyle \frac{2\,G\,M\,m\,x\,{\left(\frac{1}{\sqrt{a^2 +x^2 }}-\frac{1}{x}\right)}}{a^2 }$
 
