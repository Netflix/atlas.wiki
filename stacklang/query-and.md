## Signature

`Query Query -- Query`

## Summary

Query expression that will match iff both sub queries match.

## Examples

### `:false,:false,:and`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/4a2145bb.png"/></td>
<td></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/4a2145bb.png"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/4a2145bb.png"/></td>
<s/tr></tbody></table>


### `:false,:true,:and`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/4a2145bb.png"/></td>
<td></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/90455351.png"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/4a2145bb.png"/></td>
<s/tr></tbody></table>


### `:true,:false,:and`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/90455351.png"/></td>
<td></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/4a2145bb.png"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/4a2145bb.png"/></td>
<s/tr></tbody></table>


### `:true,:true,:and`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/90455351.png"/></td>
<td></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/90455351.png"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/90455351.png"/></td>
<s/tr></tbody></table>