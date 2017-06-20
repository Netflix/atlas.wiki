> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`TimeSeriesExpr Double -- TimeSeriesExpr`

## Summary

Restricts the maximum value of the output time series to the specified value. Values
from the input time series that are less than or equal to the maximum will not be
changed. A common use-case is to allow for auto-scaled axis up to a specified bound.

## Examples

### `name,sps,:eq,:sum,200e3,:clamp-max`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>200e3</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/90827157.png" alt="90827157.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>