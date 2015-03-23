Consider following expression:

    eval("var x=0; \
    L1:{'A'; \
        while(true){ \
            if(++x === 1) 'B'; \
            else break L1; \
        } \
    }")

This expression should return 'A' instead of 'B'.

According to the specification, when exiting a while loop, it says in section 12.6.2 step 2.e that

    If stmt.type is not continue || stmt.target is not in the current label set, then
        i. If stmt.type is break and stmt.target is in the current label set, then
            1. Return (normal, V, empty).
        ii. If stmt is an abrupt completion, return stmt.

In the above case, stmt is (break, empty, 'L1'). So it goes to step 2.e.ii and returns stmt.
Here V is 'B', but V is discarded.

You can check this by [ES5specsim](http://kotarondo.github.io/es5specsim/es5specsim.html)

On the other hand, many browsers return 'B'. I think this is a nonconformance.

NOTE: If the break statement had no label, it would go to step 2.e.i.1
where V is 'B' and 'B' is returned as the completion value of while statement.
