> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __query__

## Signature

`Query Query -- Query`

## Summary

Query expression that matches if either sub query matches. Suppose you have three time
series:

* `name=http.requests, status=200, nf.app=server`
* `name=sys.cpu, type=user, nf.app=foo`
* `name=sys.cpu, type=user, nf.app=bar`

The query `nf.app,foo,:eq,nf.app,bar,:eq,:or` would match:

* `name=sys.cpu, type=user, nf.app=foo`
* `name=sys.cpu, type=user, nf.app=bar`

Note for the example above where both sides are for the same key, [:in](query-in) is a
better option.

## Examples

### `:false,:false,:or`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d9823cbb.png" alt="d9823cbb.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d9823cbb.png" alt="d9823cbb.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d9823cbb.png" alt="d9823cbb.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `:false,:true,:or`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e22cea5d.png" alt="e22cea5d.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e22cea5d.png" alt="e22cea5d.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d9823cbb.png" alt="d9823cbb.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `:true,:false,:or`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d9823cbb.png" alt="d9823cbb.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e22cea5d.png" alt="e22cea5d.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e22cea5d.png" alt="e22cea5d.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `:true,:true,:or`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e22cea5d.png" alt="e22cea5d.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e22cea5d.png" alt="e22cea5d.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e22cea5d.png" alt="e22cea5d.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>