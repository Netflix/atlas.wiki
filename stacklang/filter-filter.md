**Signature:** `TimeSeriesExpr TimeSeriesExpr -- FilterExpr`

Filter the output based on another expression. For example, only show lines that have
a value greater than 50.

**Examples**

```
Expr: a,b,:eq,:dup,:stat-max,50,:gt,:filter

 In:
    3. a,b,:eq
    2. a,b,:eq
    1. :stat-max,50.0,:const,:gt
Out:
    2. a,b,:eq
    1. a,b,:eq,:sum,a,b,:eq,:sum,max,:stat,50.0,:const,:gt,:filter
```