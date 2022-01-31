> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`TimeSeriesExpr Double -- TimeSeriesExpr`

## Summary

Restricts the minimum value of the output time series to the specified value. Values
from the input time series that are greater than or equal to the minimum will not be
changed. A common use-case is to allow for auto-scaled axis up to a specified bound.
For more details see [:clamp-max](math-clamp‐max).

## Examples

### `name,sps,:eq,:sum,200e3,:clamp-min`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>200e3</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d1d6f6cf.png" alt="d1d6f6cf.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>