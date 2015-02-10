## Signature

`TimeSeriesExpr n:Int -- TimeSeriesExpr`

## Summary

Number of occurrences.

## Examples

### `:random,0.4.:gt,5,:rolling-count`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>3</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/82eb9ee0.png"/></td>
<td></td>
<s/tr><tr>
<td>2</td>
<td>0.4.:gt</td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>5</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':rolling-count' with stack [Random$,String,String], candidates: [TimeSeriesExpr n:Int -- TimeSeriesExpr]</td>
<s/tr></tbody></table>