**Signature:** `AggregateFunction -- DataExpr`

Consolidate using the maximum of the primary datapoints.

**Examples**

```
Expr: a,b,:eq,:cf-max

 In:
    1. a,b,:eq
Out:
    1. a,b,:eq,:sum,:cf-max
```

```
Expr: a,b,:eq,:min,:cf-max

 In:
    1. a,b,:eq,:min
Out:
    1. a,b,:eq,:min,:cf-max
```

```
Expr: a,b,:eq,:max,:cf-max

 In:
    1. a,b,:eq,:max
Out:
    1. a,b,:eq,:max
```

```
Expr: a,b,:eq,:sum,:cf-max

 In:
    1. a,b,:eq,:sum
Out:
    1. a,b,:eq,:sum,:cf-max
```

```
Expr: a,b,:eq,:count,:cf-max

 In:
    1. a,b,:eq,:count
Out:
    1. a,b,:eq,:count,:cf-max
```