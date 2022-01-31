> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`s:String e:String -- TimeSeriesExpr`

## Summary

Generates a signal line based on the specified time range. The line will be 1
within the range and 0 for all other times. The format of the start and end times
is the same as the start and end [time parameters](Time-Parameters) on the Graph
API. If the time zone is not explicitly specified, then the value from the `tz`
variable will get used. The default value for the `tz` variable is the primary
time zone used for the graph.

The following named times are supported for time spans:

 Name     | Description                                                 |
----------|-------------------------------------------------------------|
 gs       | Graph start time.                                           |
 ge       | Graph end time.                                             |
 s        | Start time for the span, can only be used for the end time. |
 e        | End time for the span, can only be used for the start time. |
 now      | Current time.                                               |
 epoch    | January 1, 1970 UTC.                                        |

Since: 1.6

## Examples

### `e-30m,ge,:time-span`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>ge</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/edecfea4.png" alt="edecfea4.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>e-30m</td>
<td></td>
</tr></tbody></table>


### `2014-02-20T13:00,s%2B30m,:time-span`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>s%2B30m</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e394de2d.png" alt="e394de2d.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>2014-02-20T13:00</td>
<td></td>
</tr></tbody></table>