> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __stateful__

## Signature

`TimeSeriesExpr training:Int alpha:Double beta:Double -- TimeSeriesExpr`

## Summary

[Double exponential smoothing](DES). For most use-cases [sliding DES](stateful-sdes)
should be used instead to ensure a deterministic prediction.

## Examples

### `name,requestsPerSecond,:eq,:sum,5,0.1,0.5,:des`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>0.5</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/6fb6a4cf.png" alt="6fb6a4cf.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>0.1</td>
<td></td>
</tr><tr>
<td>2</td>
<td>5</td>
<td></td>
</tr><tr>
<td>3</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/7a8b8418.png" alt="7a8b8418.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>