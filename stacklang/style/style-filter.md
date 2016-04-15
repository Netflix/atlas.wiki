> [[Home]] ▸ [[Stack Language Reference]] ▸ __style__

## Signature

`StyleExpr TimeSeriesExpr -- StyleExpr`

## Summary


Filter the output based on another expression. This operation is an overload to allow
applying filters after presentation settings have been set. See the
[main filter page](filter-filter) for more details on general usage.
      

## Examples

### `name,sps,:eq,:sum,(,nf.cluster,),:by,$nf.cluster,:legend,:stat-max,30e3,:gt,:filter`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/33d85dfe.png" alt="33d85dfe.png" width="286px" height="177px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/52b40513.png" alt="52b40513.png" width="286px" height="401px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0d30d0b2.png" alt="0d30d0b2.png" width="286px" height="513px"/></td>
<td></td>
<s/tr></tbody></table>