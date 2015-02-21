## Signature

`TimeSeriesExpr training:Int alpha:Double beta:Double -- TimeSeriesExpr`

## Summary

[Double exponential smoothing](DES).

## Examples

### `name,requestsPerSecond,:eq,:sum,5,0.1,0.5,:des`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>4</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0c8cb6b6.png"/></td>
<td></td>
<s/tr><tr>
<td>3</td>
<td>5</td>
<td></td>
<s/tr><tr>
<td>2</td>
<td>0.1</td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>0.5</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/4f48150e.png"/></td>
<s/tr></tbody></table>