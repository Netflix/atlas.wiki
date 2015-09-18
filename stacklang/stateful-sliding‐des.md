## Signature

`TimeSeriesExpr training:Int alpha:Double beta:Double -- TimeSeriesExpr`

## Summary

Experimental alternative to DES. Should only be used for testing and may change or be
removed in the future with no notice.

## Examples

### `name,requestsPerSecond,:eq,:sum,5,0.1,0.5,:sliding-des`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>0.5</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/b9d3161d.png"/></td>
<s/tr><tr>
<td>1</td>
<td>0.1</td>
<td></td>
<s/tr><tr>
<td>2</td>
<td>5</td>
<td></td>
<s/tr><tr>
<td>3</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0c8cb6b6.png"/></td>
<td></td>
<s/tr></tbody></table>