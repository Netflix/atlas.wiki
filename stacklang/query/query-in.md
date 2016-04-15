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
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td>name</td>
<td></td>
<s/tr></tbody></table>


### `name,(,requestsPerSecond,sps,),:in`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List(requestsPerSecond, sps)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/96c978ae.png" alt="96c978ae.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td>name</td>
<td></td>
<s/tr></tbody></table>


### `name,(,),:in`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List()</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0f71807e.png" alt="0f71807e.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td>name</td>
<td></td>
<s/tr></tbody></table>


### `ERROR:name,sps,:in`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>sps</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':in' with stack [String,String], candidates: [k:String vs:List -- Query]</td>
<s/tr><tr>
<td>1</td>
<td>name</td>
<td></td>
<s/tr></tbody></table>