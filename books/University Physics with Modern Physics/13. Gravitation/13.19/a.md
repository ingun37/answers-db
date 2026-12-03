
```matlab
function v = escape_speed(m, r)
  G = 6.67408e-11;
  v = sqrt(2*G*m/r);
end
radius = 3.24e6;
syms m
eq = escape_speed(m,radius) ==7.65e3;

m0 = solve(eq);

function g = acceleration(m,r)
  G = 6.67408e-11;
  g = G * m / r^2;
end

eval(acceleration(m0, radius))
```

```matlabTextOutput
ans = 9.0312
```

