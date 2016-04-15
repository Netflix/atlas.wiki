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
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c7d054c1.png" alt="c7d054c1.png" width="286px" height="233px"/></td>
<s/tr></tbody></table>


### `64,:per-step`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>64</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/51ab845f.png" alt="51ab845f.png" width="286px" height="233px"/></td>
<s/tr></tbody></table>


### `-64,:per-step`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>-64</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/49dfc037.png" alt="49dfc037.png" width="286px" height="233px"/></td>
<s/tr></tbody></table>