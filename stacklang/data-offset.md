## Signature

`TimeSeriesExpr Duration -- TimeSeriesExpr`

## Summary

Shift the time frame to use when fetching the data. This is used to look at a previous
interval as a point of reference, e.g., day-over-day or week-over-week.

## Examples

### `name,sps,:eq,(,name,),:by,1w,:offset`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d5acde30.png"/></td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>1w</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/988a5be1.png"/></td>
<s/tr></tbody></table>


### `name,sps,:eq,:max,PT1H,:offset`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/4fe342d7.png"/></td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>PT1H</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/90f8fba3.png"/></td>
<s/tr></tbody></table>