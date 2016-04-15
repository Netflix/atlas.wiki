> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`Expr Query -- Expr`

## Summary

Recursively AND a common query to all queries in an expression. If the first parameter
is not an expression, then it will be not be modified.

## Examples

### `name,ssCpuUser,:eq,name,DiscoveryStatus_UP,:eq,:mul,nf.app,alerttest,:eq,:cq`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/50ca9359.png" alt="50ca9359.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/4cc4e89e.png" alt="4cc4e89e.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/19313a4c.png" alt="19313a4c.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>


### `42,nf.app,alerttest,:eq,:cq`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/50ca9359.png" alt="50ca9359.png" width="286px" height="233px"/></td>
<td>42</td>
<s/tr><tr>
<td>1</td>
<td>42</td>
<td></td>
<s/tr></tbody></table>