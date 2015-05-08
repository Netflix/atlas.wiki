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

When used with [filter](#filter) the corresponding `stat-$(name)` operation can be used
to simplify filtering based on stats.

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

### `a,b,:eq,max,:stat`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>max</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/b5858f08.png"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/fb6c0e2a.png"/></td>
<td></td>
<s/tr></tbody></table>