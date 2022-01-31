> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __query__

## Signature

`k:String v:String -- Query`

## Summary

Query expression that matches time series where the value for a given key is less than
the provided value. Suppose you have three time series:

* `name=http.requests, status=200, nf.app=server`
* `name=http.requests, status=400, nf.app=server`
* `name=sys.cpu, type=user, nf.app=server`

The query `status,400,:lt` would be equivalent to an infix query like
`status < 400` and would match:

* `name=http.requests, status=200, nf.app=server`

Note that all tag values are strings and will be compared lexically not numerically. So
for example 100 would be less than 2.

## Examples

### `a,b,:lt`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>b</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/203d9458.png" alt="203d9458.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>a</td>
<td></td>
</tr></tbody></table>


### `nf.node,silverlight-003e,:lt`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>silverlight-003e</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/10f87452.png" alt="10f87452.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>nf.node</td>
<td></td>
</tr></tbody></table>


### `ERROR:name,:lt`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>name</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':lt' with stack [String], candidates: [k:String v:String -- Query], [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr]</td>
</tr></tbody></table>