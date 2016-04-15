> [[Home]] ▸ [[Stack Language Reference]] ▸ __stateful__

## Signature

`TimeSeriesExpr -- TimeSeriesExpr`

## Summary

Opposite of [:integral](stateful-integral). Computes the rate of change per step of the
input time series.

## Examples

### `1,:derivative`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/35192368.png" alt="35192368.png" width="286px" height="233px"/></td>
<s/tr></tbody></table>


### `1,:integral,:derivative`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/839bc7d9.png" alt="839bc7d9.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/58dd7a72.png" alt="58dd7a72.png" width="286px" height="233px"/></td>
<s/tr></tbody></table>