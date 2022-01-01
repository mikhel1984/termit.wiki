The list of _sympy_ commands available in _TermIt_.

## Base
Common operations.

**Expand** - expand brackets in an expression. 
```
(x+a)*(y+b)  -->  x*y + x*b + y*a + a*b
```
**Factor** - transform into the product of irreducible factors.
```
x*y + x*b + y*a + a*b  -->  (x+a)*(y+b)
```
**Simplify** - apply all available functions to simplify an expression.
```
sin(x)^2 + cos(x)^2  -->  1
```
**Collect** - collect common powers of a term in an expression. Open dialog to choose the variable.
```
e.g. for 'x':
a^x + b*x + x^2  -->  x*(a+b) + x^2
```
**Subs** - substitute one variable or expression to another. Open dialog to choose the initial and final expressions.
```
e.g. change 'a' to '2*x'
a*b  -->  2*x*b
```
**Evalf** - evaluate a float point expression.
```
sqrt(2)  -->  1.41421356
```
## Ratio
Operations with rational expressions.

**Cancel** - transform any rational function into the standard canonical form.
```
1/x + 1/(x+1)  -->  (2*x+1)/(x^2+x)
```
**Apart** - partial fraction decomposition
```
(2*x+1)/(x^2+x)  -->  1/(x+1) + 1/x
```
## Power
Operations with powers. 

**Expand exp** - expand an expression in exponent.
```
x^(a+b)  -->  x^a*x^b
```
**Expand base** - expand an expression in base.
```
(x*y)^a  -->  x^a*y^a
```
**Simplify** - simplify an exponent.
```
x^a*x^b  -->  x^(a+b)
```
## Trig
Operations with trigonometric equations.

**Expand** - expand function of sum or double of angles.
```
cos(a+b)  -->  cos(a)*cos(b) - sin(a)*sin(b)
```
**Simplify** - simplify using trigonometric identities.
```
sin(x)*tan(x)/sec(x)  -->  sin(x)^2 
```
## Log
Operations with logarithms.

**Expand** - expand product or power in a logarithm argument.
```
log(x*y^2)  -->  log(x) + 2*log(y)
```
**Combine** - simplify sum of logarithms. 
```
log(x) - log(y)  -->  log(x/y)
```
## Settings
Choose options for parsing and manipulations. 

**Evaluate** - evaluate an expression during the parsing operation (_False_ by default).

**Power as ^** - use symbol '^' for power (_True_ by default).