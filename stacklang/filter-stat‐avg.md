**Signature:** ` -- FilterExpr`

Represents the `avg,:stat` line when used with the filter operation.

**Examples**

```
Expr: ,:stat-avg

 In:

Out:
    1. :stat-avg
```

```
Expr: a,b,:eq,:stat-avg

 In:
    1. a,b,:eq
Out:
    2. a,b,:eq
    1. :stat-avg
```