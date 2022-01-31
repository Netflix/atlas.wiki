> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __query__

## Signature

`k:String -- Query`

## Summary

Query expression that matches time series that have a key with the specified name.
Suppose you have three time series:

* `name=http.requests, status=200, nf.app=server`
* `name=http.requests, status=400, nf.app=server`
* `name=sys.cpu, type=user, nf.app=server`

The query `status,:has` would match:

* `name=http.requests, status=200, nf.app=server`
* `name=http.requests, status=400, nf.app=server`

The query `type,:has` would match:

* `name=sys.cpu, type=user, nf.app=server`

## Examples

### `a,:has`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>a</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/fa852f93.png" alt="fa852f93.png" width="286px" height="233px"/></td>
</tr></tbody></table>


### `name,:has`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>name</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c8374e22.png" alt="c8374e22.png" width="286px" height="233px"/></td>
</tr></tbody></table>


### `ERROR:,:has`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td></td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':has' with stack [], candidates: [k:String -- Query]</td>
</tr></tbody></table>