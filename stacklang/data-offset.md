## Signature

`TimeSeriesExpr Duration -- TimeSeriesExpr`

## Summary

Shift the time frame to use when fetching the data. This is used to look at a previous
interval as a point of reference, e.g., day-over-day or week-over-week.

## Examples

### `name,sps,:eq,(,name,),:by,1w,:offset`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>1w</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e7b52c2f.png"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/19e3000c.png"/></td>
<td></td>
<s/tr></tbody></table>


### `name,sps,:eq,:max,PT1H,:offset`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>PT1H</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/61c711e8.png"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/ade43236.png"/></td>
<td></td>
<s/tr></tbody></table>