> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __query__

## Signature

`k:String v:String -- Query`

## Summary

Query expression that matches time series where the value for a given key is greater than
or equal to the provided value. Suppose you have three time series:

* `name=http.requests, status=200, nf.app=server`
* `name=http.requests, status=400, nf.app=server`
* `name=sys.cpu, type=user, nf.app=server`

The query `status,400,:ge` would be equivalent to an infix query like
`status >= 400` and would match:

* `name=http.requests, status=400, nf.app=server`

Note that all tag values are strings and will be compared lexically not numerically. So
for example 2 would be greater than 100.

## Examples

### `a,b,:ge`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>b</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/2c118d6d.png" alt="2c118d6d.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>a</td>
<td></td>
</tr></tbody></table>


### `nf.node,silverlight-003e,:ge`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>silverlight-003e</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/79555871.png" alt="79555871.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>nf.node</td>
<td></td>
</tr></tbody></table>


### `ERROR:name,:ge`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>name</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':ge' with stack [String], candidates: [k:String v:String -- Query], [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr]</td>
</tr></tbody></table>