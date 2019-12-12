This class is a Format of : operation(function left, function right). The class is preforming Mathematical calculation on the Complex function.
This class have the Method of : ComplexFunction (String op, function left , function right), ComplexFunction (String s), ComplexFunction (function left), f(double x), initFromString(String s), copy, plus(function f1), mul(function f1), div(function f1), max(function f1), min(function f1), comp(function f1), left, right, getOp, equals(Object other), toString().

## problem:
I Found an issue to implement the equal function. Example : f(x) = mul(x , x) and f(x) = none(x^2 , null) . Those 2 functions should be equals but if I compare operations and every function the algorithm will plot false. The solution i found is to compute f(x)(function) on every function and check if the results are equals. 

### Attention :
* operation none is throwing Exception if insert only right side or 2 functions
* The function can delete the space and insert to the complex function
