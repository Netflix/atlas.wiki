**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Converts a line from a rate per second to a rate based on the step size of the graph.
This is useful for getting an estimate of the raw number of events for a given
interval.

**Examples**

```
Expr: 0,:per-step

 In:
    1. 0
Out:
    1. 0.0,:const,:per-step
```

```
Expr: 64,:per-step

 In:
    1. 64
Out:
    1. 64.0,:const,:per-step
```

```
Expr: -64,:per-step

 In:
    1. -64
Out:
    1. -64.0,:const,:per-step
```