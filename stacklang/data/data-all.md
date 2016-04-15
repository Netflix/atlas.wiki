> [[Home]] ▸ [[Stack Language Reference]] ▸ __data__

## Signature

`Query -- DataExpr`

## Summary

Fetch all time series that match the query.

> :warning: This operation is primarily intended for debugging and can have strange
behaviour when used with rollups. Most users should use [:by](data-by) instead.

## Examples

### `name,sps,:eq,:all`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/23aa357a.png" alt="23aa357a.png" width="286px" height="2993px"/></td>
<s/tr></tbody></table>