
```matlab
function F = gravitational_force(m0, m1, r)
  G = 6.67408e-11;
  F = G*m0*m1/(r^2);
end

syms m M dist_A_M

massA = 3*m;
massB = m;

dist_A_B = 1;
dist_M_B = dist_A_B - dist_A_M;

F_A_M = gravitational_force(massA, M, dist_A_M);
F_M_B = gravitational_force(massB, M, dist_M_B);
```

(a)

```matlab
eval(solve([F_A_M == F_M_B, dist_A_M < 1], dist_A_M))
```

```matlabTextOutput
ans = 0.6340
```


(b)


