
```matlab
syms G M m a x
```

(a)

```matlab
s = sqrt(a^2 + x^2);
d_M = M / (2*pi); % d_M / d_theta
d_U = - G * m * d_M / s;
U = int(d_U, theta, [0 2*pi])
```
U = 
 $\displaystyle -\frac{G\,M\,m}{\sqrt{a^2 +x^2 }}$
 

(b)


(c)

```matlab
F = diff(U, x)
```
F = 
 $\displaystyle \frac{G\,M\,m\,x}{{{\left(a^2 +x^2 \right)}}^{3/2} }$
 

(d)


(e)

```matlab
simplify(subs(U, x, 0))
```
ans = 
 $\displaystyle -\frac{G\,M\,m}{\sqrt{a^2 }}$
 

```matlab
subs(F, x, 0)
```
ans = 
 $\displaystyle 0$
 
