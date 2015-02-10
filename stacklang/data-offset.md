**Signature:** `TimeSeriesExpr Duration -- TimeSeriesExpr`

Shift the time frame to use when fetching the data. This is used to look at a previous
interval as a point of reference, e.g., day-over-day or week-over-week.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>1w</td>
<td>a,b,:eq,:sum,PT168H,:offset,(,name,),:by,PT168H,:offset</td>
</tr><tr>
<td>1</td>
<td>a,b,:eq,:sum,(,name,),:by</td>
<td></td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>PT1H</td>
<td>a,b,:eq,:max,PT1H,:offset</td>
</tr><tr>
<td>1</td>
<td>a,b,:eq,:max</td>
<td></td>
</tr></tbody></table>