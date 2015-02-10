**Signature:** ` -- FilterExpr`

Represents the `max,:stat` line when used with the filter operation.

**Examples**

```
Expr: ,:stat-max

 In:

Out:
    1. :stat-max
```

```
Expr: a,b,:eq,:stat-max

 In:
    1. a,b,:eq
Out:
    2. a,b,:eq
    1. :stat-max
```