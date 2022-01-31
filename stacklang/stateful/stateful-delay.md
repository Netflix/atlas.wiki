> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __stateful__

## Signature

`TimeSeriesExpr n:Int -- TimeSeriesExpr`

## Summary

Delays the values by the window size. This is similar to the `:offset` operator
except that it can be applied to any input line instead of just changing the time
window fetched with a DataExpr. Short delays can be useful for alerting to detect
changes in slightly shifted trend lines.

 Since: 1.6

## Examples

### `name,requestsPerSecond,:eq,:sum,5,:delay`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>5</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/2081676c.png" alt="2081676c.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/7a8b8418.png" alt="7a8b8418.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>