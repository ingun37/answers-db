

(a)


Let's call the two balls $A$ and $B$ 


Let $F_{\textrm{AB}}$ be the gravitational force on $B$ by $A$, and $F_{\textrm{BA}}$ on $A$ by $B$.


The two forces are of same magnitude in the opposite direction therefore the net force is 0.


The net momentum is $m_A v_A +m_B v_B$. Time derivative of the net momentum is $m_A a_A +m_B a_B$ where $a$ is acceleration. It's the same as $F_{\textrm{AB}} +F_{\textrm{BA}}$ which is 0 therefore the net momentum is constant.


(b)

```matlab
G = 6.67408e-11;
mass_A = 50;
mass_B = 100;
initial_distance = 40;
total_energy = -G * mass_A * mass_B / initial_distance;
syms distance
potential_energy = -G * mass_A * mass_B / distance;
syms v_A positive
syms v_B negative
eq1 = 1/2*mass_A*v_A^2 + 1/2*mass_B*v_B^2 == total_energy-potential_energy;
eq2 = mass_A*v_A + mass_B*v_B == 0;
solution = solve([eq1, eq2]);
```

```matlabTextOutput
Warning: Solutions are only valid under certain conditions. To include parameters and conditions in the solution, specify the 'ReturnConditions' value as 'true'.
```


(i)

```matlab
solution0 = subs(solution, distance, 20);
speed_A = double(abs(solution0.v_A))
```

```matlabTextOutput
speed_A = 1.4915e-05
```

```matlab
speed_B = double(abs(solution0.v_B))
```

```matlabTextOutput
speed_B = 7.4577e-06
```


(ii)

```matlab
relative_speed = double(abs(solution0.v_A - solution0.v_B))
```

```matlabTextOutput
relative_speed = 2.2373e-05
```


(c)

```matlab
radius = 0.2;
syms d_A d_B
eq1 = d_A - d_B == initial_distance - 2*radius;
% conservative momentum implies this
eq2 = mass_A * d_A + mass_B * d_B == 0;
solution = solve([eq1 eq2])
```

```matlabTextOutput
solution = struct with fields:
    d_A: 132/5
    d_B: -66/5

```

```matlab
double(solution.d_A + radius) % Add radius because the question was from the center of the sphere to the surface collision point
```

```matlabTextOutput
ans = 26.6000
```

