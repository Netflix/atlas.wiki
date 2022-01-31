> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __query__

## Signature

`Query -- Query`

## Summary

Query expression that matches if the sub query does not matches.
Suppose you have three time series:

* `name=http.requests, status=200, nf.app=server`
* `name=sys.cpu, type=user, nf.app=foo`
* `name=sys.cpu, type=user, nf.app=bar`

The query `name,sys.cpu,:eq,:not` would match:

* `name=http.requests, status=200, nf.app=server`

## Examples

### `:false,:not`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d9823cbb.png" alt="d9823cbb.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e22cea5d.png" alt="e22cea5d.png" width="286px" height="233px"/></td>
</tr></tbody></table>


### `:true,:not`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e22cea5d.png" alt="e22cea5d.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d9823cbb.png" alt="d9823cbb.png" width="286px" height="233px"/></td>
</tr></tbody></table>