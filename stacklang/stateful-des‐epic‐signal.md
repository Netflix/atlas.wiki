## Signature

`? -- ?`

## Summary

Shorthand equivalent to writing: `noise,:sset,minPercent,:sset,maxPercent,:sset,beta,:sset,alpha,:sset,trainingSize,:sset,line,:sset,pred,line,:get,trainingSize,:get,alpha,:get,beta,:get,:des,:set,minPredNoiseBound,pred,:get,noise,:get,:sub,:set,minPredPercentBound,pred,:get,1.0,:const,minPercent,:get,:const,:fsub,:fmul,:set,maxPredNoiseBound,pred,:get,noise,:get,:add,:set,maxPredPercentBound,pred,:get,2.0,:const,1.0,:const,maxPercent,:get,:const,:fsub,:fsub,:fmul,:set,line,:get,minPredNoiseBound,:get,:lt,line,:get,minPredPercentBound,:get,:lt,:and,line,:get,maxPredNoiseBound,:get,:gt,line,:get,maxPredPercentBound,:get,:gt,:and,:or`

## Examples

### `name,sps,:eq,:sum,10,0.1,0.5,0.2,0.2,4,:des-epic-signal`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>4</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9ad2a6b.png"/></td>
<s/tr><tr>
<td>1</td>
<td>0.2</td>
<td></td>
<s/tr><tr>
<td>2</td>
<td>0.2</td>
<td></td>
<s/tr><tr>
<td>3</td>
<td>0.5</td>
<td></td>
<s/tr><tr>
<td>4</td>
<td>0.1</td>
<td></td>
<s/tr><tr>
<td>5</td>
<td>10</td>
<td></td>
<s/tr><tr>
<td>6</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png"/></td>
<td></td>
<s/tr></tbody></table>