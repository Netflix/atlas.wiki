**Signature:** `TimeSeriesExpr List -- StyleExpr`

> :warning: **Deprecated**. Use the variant with signature
> `TimeSeriesExpr Duration -- TimeSeriesExpr` instead.

Shift the time frame to use when fetching the data. The expression will be copied for
each shift value in the list.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/2955d7a8.png"/></td>
<td></td>
</tr><tr>
<td>1</td>
<td>List(0h, 1d, 1w)</td>
<td>a,b,:eq,:sum,(,0h,1d,1w,),:offset</td>
</tr></tbody></table>