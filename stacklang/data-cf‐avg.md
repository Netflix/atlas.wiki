**Signature:** `AggregateFunction -- DataExpr`

Consolidate using the average of the primary datapoints.

**Examples**

```
Expr: a,b,:eq,:cf-avg

 In:
    1. a,b,:eq
Out:
    1. a,b,:eq,:sum
```

```
Expr: a,b,:eq,:min,:cf-avg

 In:
    1. a,b,:eq,:min
Out:
    1. a,b,:eq,:min,:cf-avg
```

```
Expr: a,b,:eq,:max,:cf-avg

 In:
    1. a,b,:eq,:max
Out:
    1. a,b,:eq,:max,:cf-avg
```

```
Expr: a,b,:eq,:sum,:cf-avg

 In:
    1. a,b,:eq,:sum
Out:
    1. a,b,:eq,:sum
```

```
Expr: a,b,:eq,:count,:cf-avg

 In:
    1. a,b,:eq,:count
Out:
    1. a,b,:eq,:count
```