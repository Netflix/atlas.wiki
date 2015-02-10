**Signature:** `Query -- DataExpr`

Compute the number of time series that match the query and have a value for a given
interval.

**Examples**

```
Expr: a,b,:eq,:count

 In:
    1. a,b,:eq
Out:
    1. a,b,:eq,:count
```