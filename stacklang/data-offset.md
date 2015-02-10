## Signature

`TimeSeriesExpr Duration -- TimeSeriesExpr`

## Summary

Shift the time frame to use when fetching the data. This is used to look at a previous
interval as a point of reference, e.g., day-over-day or week-over-week.

## Examples

### `name,sps,:eq,(,name,),:by,1w,:offset`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/3458da70.png"/></td>
<td></td>
</tr><tr>
<td>1</td>
<td>1w</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/45a31e15.png"/></td>
</tr></tbody></table>


### `name,sps,:eq,:max,PT1H,:offset`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/cc897497.png"/></td>
<td></td>
</tr><tr>
<td>1</td>
<td>PT1H</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/6ebd3ca9.png"/></td>
</tr></tbody></table>