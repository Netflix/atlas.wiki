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
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0f71807e.png" alt="0f71807e.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/96ac8316.png" alt="96ac8316.png" width="286px" height="233px"/></td>
<s/tr></tbody></table>


### `:true,:not`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/96ac8316.png" alt="96ac8316.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0f71807e.png" alt="0f71807e.png" width="286px" height="233px"/></td>
<s/tr></tbody></table>