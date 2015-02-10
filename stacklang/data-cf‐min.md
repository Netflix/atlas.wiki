**Signature:** `AggregateFunction -- DataExpr`

Consolidate using the minimum of the primary datapoints.

**Examples**

```
Expr: a,b,:eq,:cf-min

 In:
    1. a,b,:eq
Out:
    1. a,b,:eq,:sum,:cf-min
```

```
Expr: a,b,:eq,:min,:cf-min

 In:
    1. a,b,:eq,:min
Out:
    1. a,b,:eq,:min
```

```
Expr: a,b,:eq,:max,:cf-min

 In:
    1. a,b,:eq,:max
Out:
    1. a,b,:eq,:max,:cf-min
```

```
Expr: a,b,:eq,:sum,:cf-min

 In:
    1. a,b,:eq,:sum
Out:
    1. a,b,:eq,:sum,:cf-min
```

```
Expr: a,b,:eq,:count,:cf-min

 In:
    1. a,b,:eq,:count
Out:
    1. a,b,:eq,:count,:cf-min
```