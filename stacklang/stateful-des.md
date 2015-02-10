**Signature:** `TimeSeriesExpr training:Int alpha:Double beta:Double -- TimeSeriesExpr`

[Double exponential smoothing](DES).

**Examples**

```
Expr: a,b,:eq,:sum,5,0.1,0.5,:des

 In:
    4. a,b,:eq,:sum
    3. 5
    2. 0.1
    1. 0.5
Out:
    1. a,b,:eq,:sum,5,0.1,0.5,:des
```