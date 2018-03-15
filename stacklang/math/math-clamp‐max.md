> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`TimeSeriesExpr Double -- TimeSeriesExpr`

## Summary

Restricts the maximum value of the output time series to the specified value. Values
from the input time series that are less than or equal to the maximum will not be
changed.

A common use-case is to allow for auto-scaled axis up to a specified bound. The
axis parameters for controlling the [axis bounds](Axis-Bounds) have the following
limitations:

- They apply to everything on the axis and cannot be targeted to a specific line.
- Are either absolute or set based on the data. For data with occasional spikes
  this can hide important details.

Consider the following graph:

/api/v1/graph?q=:random,10,:random,:mul,ge-30m,ge,:time-span,:mul,:add,1e6,ge-15m,ge-14m,:time-span,:mul,:add&e=2018-03-15T00:00&no_legend=1&h=200

The spike makes it difficult to make out any detail for other times. One option
to handle this is to use an alternate [axis scale](Axis-Scale) such as
[logarithmic](Axis-Scale#logarithmic) that gives a higher visual weight to the smaller
values. However, it is often easier for a user to reason about a linear scale, in
particular, for times when there is no spike in the graph window. If there is a known
max reasonable value, then the `:clamp-max` operator can be used to restrict the line
if and only if it exceeds the designated max. For example, if we limit the graph above
to 25:

/api/v1/graph?q=:random,10,:random,:mul,ge-30m,ge,:time-span,:mul,:add,1e6,ge-15m,ge-14m,:time-span,:mul,:add,25,:clamp-max&e=2018-03-15T00:00&no_legend=1&h=200

## Examples

### `name,sps,:eq,:sum,200e3,:clamp-max`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>200e3</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/90827157.png" alt="90827157.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>