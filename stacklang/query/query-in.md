> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __query__

## Signature

`k:String vs:List -- Query`

## Summary

Query expression that matches time series where the value for a given key is in the
provided set. Suppose you have three time series:

* `name=http.requests, status=200, nf.app=server`
* `name=sys.cpu, type=user, nf.app=foo`
* `name=sys.cpu, type=user, nf.app=bar`

The query `nf.app,(,foo,bar,),:in` would match:

* `name=sys.cpu, type=user, nf.app=foo`
* `name=sys.cpu, type=user, nf.app=bar`

## Examples

### `name,(,sps,),:in`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List(sps)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>name</td>
<td></td>
</tr></tbody></table>


### `name,(,requestsPerSecond,sps,),:in`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List(requestsPerSecond, sps)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/660e6e2d.png" alt="660e6e2d.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>name</td>
<td></td>
</tr></tbody></table>


### `name,(,),:in`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List()</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d9823cbb.png" alt="d9823cbb.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>name</td>
<td></td>
</tr></tbody></table>


### `ERROR:name,sps,:in`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>sps</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':in' with stack [String,String], candidates: [k:String vs:List -- Query]</td>
</tr><tr>
<td>1</td>
<td>name</td>
<td></td>
</tr></tbody></table>