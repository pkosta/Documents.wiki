Concept 1: [Not the Hoisting Concept]
JavaScript allows the variable to be used even if it is not declared. Considered as the global scope.
And JavaScript in **strict mode does not allow variables to be used if they are not declared.** [Disallow this behavior] 

**Hoisting Concept:**
Hoisting is the JavaScript's default behavior of moving all the declarations to the top of the current scope (to the top of current script or current function).
Hoisting Behavior is not impacted by "use strict";

====
`
console.log(x(10, 5));
function x(a,b) {
   return a+b;
}
`
==> 15 output...no hoisting...no var variable.

`
console.log(x(10,5));
var x = function(a, b) {
   return a+b ;
}
`
==> x is not a function...as the var x; reaches to the top of the declaration but when calling x() as the function, the Js does not know that it is exactly a function. Instead, it is undefined until that moment of code execution.

`
console.log(x);
var x = function(a, b) {
   return a + b;
}
`
===> undefined. As explained above in second case.