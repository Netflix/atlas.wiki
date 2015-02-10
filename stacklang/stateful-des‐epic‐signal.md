**Signature:** `? -- ?`

Shorthand equivalent to writing: `noise,:sset,minPercent,:sset,maxPercent,:sset,beta,:sset,alpha,:sset,trainingSize,:sset,line,:sset,pred,line,:get,trainingSize,:get,alpha,:get,beta,:get,:des,:set,minPredNoiseBound,pred,:get,noise,:get,:sub,:set,minPredPercentBound,pred,:get,1.0,:const,minPercent,:get,:const,:sub,:mul,:set,maxPredNoiseBound,pred,:get,noise,:get,:add,:set,maxPredPercentBound,pred,:get,2.0,:const,1.0,:const,maxPercent,:get,:const,:sub,:sub,:mul,:set,line,:get,minPredNoiseBound,:get,:lt,line,:get,minPredPercentBound,:get,:lt,:and,line,:get,maxPredNoiseBound,:get,:gt,line,:get,maxPredPercentBound,:get,:gt,:and,:or`

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>7</td>
<td>42</td>
<td></td>
</tr><tr>
<td>6</td>
<td>10</td>
<td></td>
</tr><tr>
<td>5</td>
<td>0.1</td>
<td></td>
</tr><tr>
<td>4</td>
<td>0.5</td>
<td></td>
</tr><tr>
<td>3</td>
<td>0.2</td>
<td></td>
</tr><tr>
<td>2</td>
<td>0.2</td>
<td></td>
</tr><tr>
<td>1</td>
<td>4</td>
<td>42.0,:const,42.0,:const,10,0.1,0.5,:des,4.0,:const,:sub,:lt,42.0,:const,42.0,:const,10,0.1,0.5,:des,1.0,:const,0.2,:const,:sub,:mul,:lt,:and,42.0,:const,42.0,:const,10,0.1,0.5,:des,4.0,:const,:add,:gt,42.0,:const,42.0,:const,10,0.1,0.5,:des,2.0,:const,1.0,:const,0.2,:const,:sub,:sub,:mul,:gt,:and,:or</td>
</tr></tbody></table>