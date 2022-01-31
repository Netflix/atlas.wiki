> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

` -- TimeSeriesExpr`

## Summary

Generate a time series that appears to be random noise for the purposes of
experimentation and generating sample data. To ensure that the line is deterministic
and reproducible it actually is based on a hash of the timestamp. Each datapoint is a
value between 0.0 and 1.0.

## Examples

### `,:random`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f511ef74.png" alt="f511ef74.png" width="286px" height="233px"/></td>
</tr></tbody></table>