**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Converts a line from a rate per second to a rate based on the step size of the graph.
This is useful for getting an estimate of the raw number of events for a given
interval.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>0</td>
<td>0.0,:const,:per-step</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>64</td>
<td>64.0,:const,:per-step</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>-64</td>
<td>-64.0,:const,:per-step</td>
</tr></tbody></table>