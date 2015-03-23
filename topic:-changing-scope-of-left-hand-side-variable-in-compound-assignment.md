Consider following program:

    var x = 'A';
    (function(){
        x += eval("var x; x = 'B'");
    })();

After this program is executed, x should be 'AB' instead of 'A'.

According to the specification, when evaluating a compound assignment, it says in section 11.13.2 that

    1. Let lref be the result of evaluating LeftHandSideExpression.
    2. Let lval be GetValue(lref).
    3. Let rref be the result of evaluating AssignmentExpression.
    4. Let rval be GetValue(rref).
    5. Let r be the result of applying operator @ to lval and rval.
    6. Throw a SyntaxError exception if the following conditions are all true ...
    7. Call PutValue(lref, r).

In the above case, LeftHandSideExpression is 'x'. After step 1, lref is a reference value which refers to the variable 'x' declared outside the function because the right-hand-side eval is not called yet. (NOTE: Evaluation of Identifier Reference is defined in section 11.1.2 which directs to Identifier Resolution in section 10.3.1 where the scope is resolved.)

After step 3, although new variable 'x' has been declared inside the function which covers outside variable 'x', lref is unchanged and still pointing to the outside variable 'x'. Consequently in step 7, the value of r is stored in the outside variable 'x'. 

You can check the detail by [ES5specsim](http://kotarondo.github.io/es5specsim/es5specsim.html) with your browser's debugging feature enabled.

On the other hand, Chrome41 results x to be 'A'. I think this is a nonconformance.
