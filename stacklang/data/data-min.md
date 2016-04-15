> [[Home]] ▸ [[Stack Language Reference]] ▸ __data__

## Signature

`Query -- DataExpr`

## Summary

For each interval compute the min of the values from all the time series that match
the query.

 Min     | 1.0 | 4.0 | NaN |
---------|-----|-----|-----|
 Input 1 | 2.0 | 4.0 | NaN |
 Input 2 | 1.0 | NaN | NaN |

## Examples

### `name,sps,:eq,:min`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/1ffcd204.png" alt="1ffcd204.png" width="286px" height="233px"/></td>
<s/tr></tbody></table>