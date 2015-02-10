**Signature:** ` -- FilterExpr`

Represents the `total,:stat` line when used with the filter operation.

**Examples**

```
Expr: ,:stat-total

 In:

Out:
    1. :stat-total
```

```
Expr: a,b,:eq,:stat-total

 In:
    1. a,b,:eq
Out:
    2. a,b,:eq
    1. :stat-total
```