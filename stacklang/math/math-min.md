> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`TimeSeriesExpr -- TimeSeriesExpr`

## Summary

Compute the min of all the time series that result from the previous expression.

## Examples

### `name,sps,:eq,:sum,:min`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<s/tr></tbody></table>


### `name,sps,:eq,:max,(,nf.cluster,),:by,:min`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/50cb124b.png" alt="50cb124b.png" width="286px" height="513px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/fb64c047.png" alt="fb64c047.png" width="286px" height="233px"/></td>
<s/tr></tbody></table>