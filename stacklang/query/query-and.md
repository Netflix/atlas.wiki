> [[Home]] ▸ [[Stack Language Reference]] ▸ __query__

## Signature

`Query Query -- Query`

## Summary

Query expression that matches if both sub queries match. Suppose you have three time
series:

* `name=http.requests, status=200, nf.app=server`
* `name=sys.cpu, type=user, nf.app=foo`
* `name=sys.cpu, type=user, nf.app=bar`

The query `name,sys.cpu,:eq,nf.app,foo,:eq,:and` would match:

* `name=sys.cpu, type=user, nf.app=foo`

## Examples

### `:false,:false,:and`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0f71807e.png" alt="0f71807e.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0f71807e.png" alt="0f71807e.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0f71807e.png" alt="0f71807e.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>


### `:false,:true,:and`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/96ac8316.png" alt="96ac8316.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0f71807e.png" alt="0f71807e.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0f71807e.png" alt="0f71807e.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>


### `:true,:false,:and`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0f71807e.png" alt="0f71807e.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0f71807e.png" alt="0f71807e.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/96ac8316.png" alt="96ac8316.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>


### `:true,:true,:and`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/96ac8316.png" alt="96ac8316.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/96ac8316.png" alt="96ac8316.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/96ac8316.png" alt="96ac8316.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>