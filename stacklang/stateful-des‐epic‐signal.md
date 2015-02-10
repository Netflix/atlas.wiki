**Signature:** `? -- ?`

Shorthand equivalent to writing: `noise,:sset,minPercent,:sset,maxPercent,:sset,beta,:sset,alpha,:sset,trainingSize,:sset,line,:sset,pred,line,:get,trainingSize,:get,alpha,:get,beta,:get,:des,:set,minPredNoiseBound,pred,:get,noise,:get,:sub,:set,minPredPercentBound,pred,:get,1.0,:const,minPercent,:get,:const,:sub,:mul,:set,maxPredNoiseBound,pred,:get,noise,:get,:add,:set,maxPredPercentBound,pred,:get,2.0,:const,1.0,:const,maxPercent,:get,:const,:sub,:sub,:mul,:set,line,:get,minPredNoiseBound,:get,:lt,line,:get,minPredPercentBound,:get,:lt,:and,line,:get,maxPredNoiseBound,:get,:gt,line,:get,maxPredPercentBound,:get,:gt,:and,:or`

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>7</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/d29840a9.png"/></td>
<td></td>
</tr><tr>
<td>6</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/a2f7239e.png"/></td>
<td></td>
</tr><tr>
<td>5</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/e6a50953.png"/></td>
<td></td>
</tr><tr>
<td>4</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/0199f724.png"/></td>
<td></td>
</tr><tr>
<td>3</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/5c95a5af.png"/></td>
<td></td>
</tr><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/5c95a5af.png"/></td>
<td></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/6ecb5a69.png"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/5cfcf0a5.png"/></td>
</tr></tbody></table>