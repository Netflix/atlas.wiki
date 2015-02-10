**Signature:** `items:List f:List -- f(items[0]) ... f(items[N])`

For each item in a list push it on the stack and apply a function.

**Examples**

```
Expr: (,a,b,),(,:dup,),:each

 In:
    2. List(a, b)
    1. List(:dup)
Out:
    4. b
    3. b
    2. a
    1. a
```