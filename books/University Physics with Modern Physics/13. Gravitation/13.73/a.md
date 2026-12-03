
```matlab
syms M a x R m G theta

slope = sqrt(x^2 + a^2);

magnitude = G*M*m/(slope^2)/(2*pi); % * d_theta
ring_point = a.*[0;sin(theta);cos(theta)];
sphere_position = [x;0;0];
gravity_dir = sphere_position - ring_point;
gravity_force = magnitude * gravity_dir/slope;

int(gravity_force, theta, 0,2*pi)
```
ans = 

  $$ \displaystyle \left(\begin{array}{c} \frac{G\,M\,m\,x}{{{\left(a^2 +x^2 \right)}}^{3/2} }\newline 0\newline 0 \end{array}\right) $$ 
 
