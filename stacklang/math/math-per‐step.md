> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`TimeSeriesExpr -- TimeSeriesExpr`

## Summary

Converts a line from a rate per second to a rate based on the step size of the graph.
This is useful for getting an estimate of the raw number of events for a given
interval.

## Examples

### `0,:per-step`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/47a4dd1e.png" alt="47a4dd1e.png" width="286px" height="233px"/></td>
</tr></tbody></table>


### `64,:per-step`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>64</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/99238c17.png" alt="99238c17.png" width="286px" height="233px"/></td>
</tr></tbody></table>


### `-64,:per-step`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>-64</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/dcca0eb7.png" alt="dcca0eb7.png" width="286px" height="233px"/></td>
</tr></tbody></table>