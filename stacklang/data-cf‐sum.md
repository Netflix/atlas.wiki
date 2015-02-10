**Signature:** `AggregateFunction -- DataExpr`

Consolidate using the sum of the primary datapoints.

**Examples**

```
Expr: a,b,:eq,:cf-sum

 In:
    1. a,b,:eq
Out:
    1. a,b,:eq,:sum,:cf-sum
```

```
Expr: a,b,:eq,:min,:cf-sum

 In:
    1. a,b,:eq,:min
Out:
    1. a,b,:eq,:min,:cf-sum
```

```
Expr: a,b,:eq,:max,:cf-sum

 In:
    1. a,b,:eq,:max
Out:
    1. a,b,:eq,:max,:cf-sum
```

```
Expr: a,b,:eq,:sum,:cf-sum

 In:
    1. a,b,:eq,:sum
Out:
    1. a,b,:eq,:sum,:cf-sum
```

```
Expr: a,b,:eq,:count,:cf-sum

 In:
    1. a,b,:eq,:count
Out:
    1. a,b,:eq,:count,:cf-sum
```