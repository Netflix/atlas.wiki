> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`Query -- TimeSeriesExpr`

## Summary

Compute standard deviation for [timers](http://netflix.github.io/spectator/en/latest/intro/timer/)
and [distribution summaries](http://netflix.github.io/spectator/en/latest/intro/dist-summary/).

## Examples

### `name,playback.startLatency,:eq,:dist-stddev`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/38448178.png" alt="38448178.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/a941b80a.png" alt="a941b80a.png" width="286px" height="233px"/></td>
</tr></tbody></table>