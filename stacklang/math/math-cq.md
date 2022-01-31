> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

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
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/439dc2eb.png" alt="439dc2eb.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c317636f.png" alt="c317636f.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/136697f4.png" alt="136697f4.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `42,nf.app,alerttest,:eq,:cq`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/439dc2eb.png" alt="439dc2eb.png" width="286px" height="233px"/></td>
<td>42</td>
</tr><tr>
<td>1</td>
<td>42</td>
<td></td>
</tr></tbody></table>