**Signature:** `TimeSeriesExpr training:Int alpha:Double beta:Double -- TimeSeriesExpr`

[Double exponential smoothing](DES).

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>0.5</td>
<td>a,b,:eq,:sum,5,0.1,0.5,:des</td>
</tr><tr>
<td>1</td>
<td>0.1</td>
<td></td>
</tr><tr>
<td>2</td>
<td>5</td>
<td></td>
</tr><tr>
<td>3</td>
<td>a,b,:eq,:sum</td>
<td></td>
</tr></tbody></table>