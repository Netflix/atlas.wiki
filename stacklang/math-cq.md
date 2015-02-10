**Signature:** `Expr Query -- Expr`

Recursively AND a common query to all queries in an expression.

**Examples**

```
Expr: a,b,:eq,42,:add,c,d,:eq,:mul,app,foo,:eq,:cq

 In:
    2. a,b,:eq,:sum,42.0,:const,:add,c,d,:eq,:sum,:mul
    1. app,foo,:eq
Out:
    1. a,b,:eq,app,foo,:eq,:and,:sum,42.0,:const,:add,c,d,:eq,app,foo,:eq,:and,:sum,:mul
```