
```matlab
function F = gravitational_pull(m0, m1, r)
  G = 6.67408e-11;
  F = G*m0*m1/(r^2);
end

massA = 0.260;
massP = 0.010;
distance = 10e-2; % m

F_A_mag = gravitational_pull(massA, massP, distance);
positionA = [8,6];
F_A = positionA / norm(positionA) * F_A_mag;
F_B = [-F_A(1), F_A(2)];
F=F_A + F_B;
direction = F / norm(F)
```

```matlabTextOutput
direction = 1x2
     0     1

```

```matlab
acceleration = norm(F) / massP
```

```matlabTextOutput
acceleration = 2.0823e-09
```

