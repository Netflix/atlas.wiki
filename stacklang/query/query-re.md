> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __query__

## Signature

`k:String v:String -- Query`

## Summary

Query expression that matches time series with a value that matches the provided regular
expression.

> :warning: Regular expressions without a clear prefix force a full scan and should be
avoided.

See the [java regular expression](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html)
docs for more information about supported patterns. The regex will be anchored to the start
and should have a clear prefix.

Suppose you have four time series:

* `name=http.requests, status=200, nf.app=server`
* `name=http.requests, status=400, nf.app=server`
* `name=http.requests, status=404, nf.app=server`
* `name=sys.cpu, type=user, nf.app=server`

The query `status,4(?!04),:re` would match 4xx status codes other than 404:

* `name=http.requests, status=400, nf.app=server`

## Examples

### `name,DiscoveryStatus_(UP|DOWN),:re`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>DiscoveryStatus_(UP|DOWN)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/16557e19.png" alt="16557e19.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>name</td>
<td></td>
</tr></tbody></table>


### `name,discoverystatus_(Up|Down),:re`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>discoverystatus_(Up|Down)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/eb947e7f.png" alt="eb947e7f.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>name</td>
<td></td>
</tr></tbody></table>


### `ERROR:name,:re`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>name</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':re' with stack [String], candidates: [k:String v:String -- Query]</td>
</tr></tbody></table>