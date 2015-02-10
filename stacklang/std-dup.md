**Signature:** `a -- a a`

Duplicate the item on the top of the stack.

**Examples**

```
Expr: a,:dup

 In:
    1. a
Out:
    2. a
    1. a
```

```
Expr: a,b,:dup

 In:
    2. a
    1. b
Out:
    3. a
    2. b
    1. b
```

```
Expr: ,:dup

 In:

Out:
IllegalStateException: no matches for word ':dup' with stack [], candidates: [a -- a a]
```