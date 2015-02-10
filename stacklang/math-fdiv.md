**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a / b)` where `a`
 and `b` are the corresponding intervals in the input time series. If `b` is 0, then
 NaN will be returned as the value for the interval.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/2955d7a8.png"/></td>
<td></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/d29840a9.png"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/edcd2d6e.png"/></td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/2955d7a8.png"/></td>
<td></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/881531bb.png"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/0bd1952b.png"/></td>
</tr></tbody></table>