> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __filter__

## Signature

`TimeSeriesExpr String -- FilterExpr`

## Summary

Create a summary line showing the value of the specified statistic for the input line.
Valid statistic values are `avg`, `max`, `min`, `last`, and `total`. For example:

 Input          |   0 |   5 |   1 |   3 |   1 | NaN |
----------------|-----|-----|-----|-----|-----|-----|
 `avg,:stat`    |   2 |   2 |   2 |   2 |   2 |   2 |
 `max,:stat`    |   5 |   5 |   5 |   5 |   5 |   5 |
 `min,:stat`    |   0 |   0 |   0 |   0 |   0 |   0 |
 `last,:stat`   |   1 |   1 |   1 |   1 |   1 |   1 |
 `total,:stat`  |  10 |  10 |  10 |  10 |  10 |  10 |
 `count,:stat`  |   5 |   5 |   5 |   5 |   5 |   5 |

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

### `name,sps,:eq,:sum,avg,:stat`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>avg</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/3bbea68e.png" alt="3bbea68e.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,:sum,max,:stat`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>max</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/872ca1d0.png" alt="872ca1d0.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,:sum,min,:stat`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>min</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/21c2c5f8.png" alt="21c2c5f8.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,:sum,last,:stat`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>last</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/57b02ecd.png" alt="57b02ecd.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,:sum,total,:stat`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>total</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/85045b5b.png" alt="85045b5b.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,:sum,count,:stat`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>count</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c4d0d0b8.png" alt="c4d0d0b8.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>