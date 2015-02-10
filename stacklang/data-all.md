**Signature:** `Query -- DataExpr`

Fetch all time series that match the query.

> :warning: This operation is primarily intended for debugging and can have strange
behaviour when used with rollups. Most users should use [:by](#by) instead.

**Examples**

```
Expr: a,b,:eq,:all

 In:
    1. a,b,:eq
Out:
    1. a,b,:eq,:all
```