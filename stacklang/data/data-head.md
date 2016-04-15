> [[Home]] ▸ [[Stack Language Reference]] ▸ __data__

## Signature

`DataExpr Int -- DataExpr`

## Summary

Restrict the output to the first `N` lines from the input expression. The lines will be
chosen based on a lexical ordering of the group by keys.

Since: 1.5.0

## Examples

### `name,sps,:eq,4,:head`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>4</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>


### `name,sps,:eq,:sum,4,:head`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>4</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>


### `name,sps,:eq,:all,2,:head`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c5c17917.png" alt="c5c17917.png" width="286px" height="289px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/23aa357a.png" alt="23aa357a.png" width="286px" height="2993px"/></td>
<td></td>
<s/tr></tbody></table>


### `name,sps,:eq,(,nf.asg,nf.zone,),:by,2,:head`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/bea5db6b.png" alt="bea5db6b.png" width="286px" height="177px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/a0d18680.png" alt="a0d18680.png" width="286px" height="177px"/></td>
<td></td>
<s/tr></tbody></table>


### `ERROR:name,sps,:eq,(,nf.asg,nf.zone,),:by,0,:head`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>0</td>
<td>:bangbang: <b>IllegalArgumentException:</b> requirement failed: number of matches must be > 0</td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/a0d18680.png" alt="a0d18680.png" width="286px" height="177px"/></td>
<td></td>
<s/tr></tbody></table>


### `ERROR:name,sps,:eq,(,nf.asg,nf.zone,),:by,-1,:head`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>-1</td>
<td>:bangbang: <b>IllegalArgumentException:</b> requirement failed: number of matches must be > 0</td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/a0d18680.png" alt="a0d18680.png" width="286px" height="177px"/></td>
<td></td>
<s/tr></tbody></table>


### `ERROR:42,1,:head`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>1</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':head' with stack [String,String], candidates: [DataExpr Int -- DataExpr]</td>
<s/tr><tr>
<td>1</td>
<td>42</td>
<td></td>
<s/tr></tbody></table>