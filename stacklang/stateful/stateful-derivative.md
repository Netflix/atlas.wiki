> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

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
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/ccc24bf6.png" alt="ccc24bf6.png" width="286px" height="233px"/></td>
</tr></tbody></table>


### `1,:integral,:derivative`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5ba3763a.png" alt="5ba3763a.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/52094cd4.png" alt="52094cd4.png" width="286px" height="233px"/></td>
</tr></tbody></table>