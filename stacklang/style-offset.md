## Signature

`TimeSeriesExpr List -- StyleExpr`

## Summary

> :warning: **Deprecated**. Use the variant with signature
> `TimeSeriesExpr Duration -- TimeSeriesExpr` instead.

Shift the time frame to use when fetching the data. The expression will be copied for
each shift value in the list.

## Examples

### `name,sps,:eq,:sum,(,0h,1d,1w,),:offset`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/2b59266d.png"/></td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>List(0h, 1d, 1w)</td>
<td>name,sps,:eq,:sum,(,0h,1d,1w,),:offset</td>
<s/tr></tbody></table>