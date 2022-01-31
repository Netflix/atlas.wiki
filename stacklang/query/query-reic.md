> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __query__

## Signature

`k:String v:String -- Query`

## Summary

Query expression that matches time series with a value that matches the provided regular
expression with case insensitive matching enabled.

> :warning: This operation always requires a full scan and should be avoided if at all
possible. Queries using this operation may be de-priortized.

See the [java regular expression](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html)

Suppose you have three time series:

* `name=http.numRequests, status=200, nf.app=server`
* `name=http.numrequests, status=400, nf.app=server`
* `name=sys.cpu, type=user, nf.app=server`

The query `name,http.numrequests,:reic` would match:

* `name=http.numRequests, status=200, nf.app=server`
* `name=http.numrequests, status=400, nf.app=server`

## Examples

### `name,DiscoveryStatus_(UP|DOWN),:reic`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>DiscoveryStatus_(UP|DOWN)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/82b7bf5e.png" alt="82b7bf5e.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>name</td>
<td></td>
</tr></tbody></table>


### `name,discoverystatus_(Up|Down),:reic`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>discoverystatus_(Up|Down)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/58fccd29.png" alt="58fccd29.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>name</td>
<td></td>
</tr></tbody></table>


### `ERROR:name,:reic`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>name</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':reic' with stack [String], candidates: [k:String v:String -- Query]</td>
</tr></tbody></table>