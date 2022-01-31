> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`TimeSeriesExpr -- TimeSeriesExpr`

## Summary

Compute the sum of all the time series that result from the previous expression.
To compute sum of all the time series that match a query, refer to
[data/:sum](data-sum) instead.

## Examples

### `name,sps,:eq,:sum,:sum`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
</tr></tbody></table>


### `name,sps,:eq,:max,(,nf.cluster,),:by,:sum`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/714ec7af.png" alt="714ec7af.png" width="286px" height="513px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/1d57e056.png" alt="1d57e056.png" width="286px" height="233px"/></td>
</tr></tbody></table>