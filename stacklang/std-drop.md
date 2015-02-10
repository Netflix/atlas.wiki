**Signature:** `a -- `

Remove the item on the top of the stack.

**Examples**

```
Expr: a,b,c,:drop

 In:
    3. a
    2. b
    1. c
Out:
    2. a
    1. b
```

```
Expr: ,:drop

 In:

Out:
IllegalStateException: no matches for word ':drop' with stack [], candidates: [a -- ]
```