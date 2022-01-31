> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`Query -- TimeSeriesExpr`

## Summary

Compute the average recorded value for [timers] and [distribution summaries]. This
is calculated by dividing the total amount recorded by the number of recorded values.

[timers]: http://netflix.github.io/spectator/en/latest/intro/timer/
[distribution summaries]: http://netflix.github.io/spectator/en/latest/intro/dist-summary/

## Examples

### `name,playback.startLatency,:eq,:dist-avg`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/38448178.png" alt="38448178.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/777756bc.png" alt="777756bc.png" width="286px" height="233px"/></td>
</tr></tbody></table>