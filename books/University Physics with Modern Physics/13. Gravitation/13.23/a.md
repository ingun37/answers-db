
```matlab

K = 2e6;

syms U

T = U/2;

potential = solve(U/2 == K+U)
```
potential = 
 $\displaystyle -4000000$
 

```matlab
total = subs(T, U, potential)
```
total = 
 $\displaystyle -2000000$
 
