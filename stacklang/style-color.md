**Signature:** `TimeSeriesExpr String -- StyleExpr`

Set the color for the line. The value should be one of:

* [Hex triplet]
  (http://en.wikipedia.org/wiki/Web_colors#Hex_triplet), e.g. f00 is red.
* 6 digit hex RBG, e.g. ff0000 is red.
* 8 digit hex ARGB, e.g. ffff0000 is red. The first byte is the [alpha](#alpha) setting
  to use with the color.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/2955d7a8.png"/></td>
<td></td>
</tr><tr>
<td>1</td>
<td>ff0000</td>
<td>a,b,:eq,:sum,ff0000,:color</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/2955d7a8.png"/></td>
<td></td>
</tr><tr>
<td>1</td>
<td>f00</td>
<td>a,b,:eq,:sum,f00,:color</td>
</tr></tbody></table>