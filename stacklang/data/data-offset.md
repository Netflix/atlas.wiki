> [[Home]] ▸ [[Stack Language Reference]] ▸ __data__

## Signature

`TimeSeriesExpr Duration -- TimeSeriesExpr`

## Summary

Shift the time frame to use when fetching the data. This is used to look at a previous
interval as a point of reference, e.g., day-over-day or week-over-week.

## Examples

### `name,sps,:eq,(,name,),:by,1w,:offset`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>1w</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/ef4b28b3.png" alt="ef4b28b3.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/64a1fe3a.png" alt="64a1fe3a.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>


### `name,sps,:eq,:max,PT1H,:offset`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>PT1H</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/2307c044.png" alt="2307c044.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/8eed948d.png" alt="8eed948d.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>