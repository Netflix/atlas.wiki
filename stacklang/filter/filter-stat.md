> [[Home]] ▸ [[Stack Language Reference]] ▸ __filter__

## Signature

`TimeSeriesExpr String -- FilterExpr`

## Summary

Create a summary line showing the value of the specified statistic for the input line.
Valid statistic values are `min`, `max`, `avg`, and `total`. For example:

 Input          |  0 |  5 |  1 |  3 |  1 |
----------------|----|----|----|----|----|
 `max,:stat`    |  5 |  5 |  5 |  5 |  5 |
 `min,:stat`    |  0 |  0 |  0 |  0 |  0 |
 `avg,:stat`    |  2 |  2 |  2 |  2 |  2 |
 `total,:stat`  | 10 | 10 | 10 | 10 | 10 |

When used with [filter](filter-filter) the corresponding `stat-$(name)` operation can be
used to simplify filtering based on stats.

```
name,requestsPerSecond,:eq,:sum,
:dup,max,:stat,50,:lt,
:over,min,:stat,100,:gt,
:or,:filter
```

Could be rewritten as:

```
name,requestsPerSecond,:eq,:sum,
:stat-max,50,:lt,:stat-min,100,:gt,:or,:filter
```

The `stat-min` and `stat-max` operations will get rewritten to be the corresponding
call to `stat` on the first expression passed to `filter`.

## Examples

### `name,sps,:eq,:sum,max,:stat`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>max</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c740063f.png" alt="c740063f.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>


### `name,sps,:eq,:sum,min,:stat`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>min</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/7f5631a4.png" alt="7f5631a4.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>


### `name,sps,:eq,:sum,avg,:stat`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>avg</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d2587790.png" alt="d2587790.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>


### `name,sps,:eq,:sum,total,:stat`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>total</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/a6a7d121.png" alt="a6a7d121.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>