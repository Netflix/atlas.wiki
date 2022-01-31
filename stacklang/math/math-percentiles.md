> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`DataExpr percentiles:List -- Expr`

## Summary

Estimate percentiles for a timer or distribution summary. The data must have been
published appropriately to allow the approximation. If using
[spectator](http://netflix.github.io/spectator/en/latest/), then see
[PercentileTimer](http://netflix.github.io/spectator/en/latest/javadoc/spectator-api/com/netflix/spectator/api/histogram/PercentileTimer.html)
and
[PercentileDistributionSummary](http://netflix.github.io/spectator/en/latest/javadoc/spectator-api/com/netflix/spectator/api/histogram/PercentileDistributionSummary.html)
helper classes.

The percentile values can be shown in the legend using `$percentile`.

Since: 1.5.0 (first in 1.5.0-rc.4)

## Examples

### `name,requestLatency,:eq,(,25,50,90,),:percentiles`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List(25, 50, 90)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/de509efb.png" alt="de509efb.png" width="286px" height="345px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/101a0f31.png" alt="101a0f31.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>