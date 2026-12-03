
```matlab
function V = get_volume(diameter)
  V = 4/3 * pi * (diameter/2)^3;
end
function g = get_gravity_acc(average_density, diameter)
  syms M R V G positive
  g = G * M / R^2;
  g = subs(g, R^2, V*3/R/4/pi);
  g = subs(g, M/V, average_density);
  g = subs(g, R, diameter/2);
end
```

(a)

```matlab
syms rho D
get_gravity_acc(rho, D)
```
ans = 
 $\displaystyle \frac{2\,\pi \,\textrm{D}\,G\,\rho }{3}$
 

```matlab
labels = ["Mercury";"Venus";"Earth";"Mars" ;"Jupiter";"Saturn";"Uranus";"Neptune"];
Ds =     [4879e3   ;12104e3;12756e3;6792e3 ;142984e3 ;120536e3;51118e3 ;49528e3  ];
gs =     [3.7      ;8.9    ;9.8    ;3.7    ;23.1     ;9.0     ;8.7     ;11.0     ];
Ms =     [3.3e23   ;4.87e24;5.97e24;6.42e23;1.9e27   ;5.68e26 ;8.68e25 ;1.02e26  ];
Vs = arrayfun(@(D) get_volume(D), Ds);
rhos = arrayfun(@(M,V) M/V, Ms, Vs);
syms G
accs = arrayfun(@(rho, D) subs(get_gravity_acc(rho,D),G,6.67408e-11), rhos, Ds);

data = table(labels, Ds, gs, accs, rhos, RowNames=labels);
%data.labels = categorical(data.labels, data.labels)
data = sortrows(data, "Ds");
plot(data,"Ds",["gs","accs"])
```

![figure_0.png](./a_media/figure_0.png)

(b)

```matlab
data = sortrows(data, "rhos", "descend");
bar(data.labels, data.rhos)
```

![figure_1.png](./a_media/figure_1.png)

(d)

```matlab
double(subs(get_gravity_acc(data.rhos('Earth'), data.Ds('Saturn')), G, 6.67408e-11))
```

```matlabTextOutput
ans = 92.5548
```

