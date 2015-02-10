ignature:** `TimeSeriesExpr String -- StyleExpr`

The width of the stroke used when drawing the line.

**Examples**

<table>
  <thead>
    <th>Pos</th>
    <th>Input</th>
    <th>Output</th>
  <thead>
  <tbody>
    <tr>
      <td>2</td>
      <td>
```scala
graph.image("a,b,:eq,:sum,(,name,),:by", false)
```
     </td>
      <td></td>
    </tr>
    <tr>
      <td>1</td>
      <td>
```scala
graph.image("2", false)
```
      </td>
      <td>
```scala
graph.image("a,b,:eq,:sum,(,name,),:by,2,:lw", false)
```
      </td>
    </tr>
  </tbody>
</table>

| Pos  | Input      | Output     | 
|------|------------|------------|
| 2    | ```scala
graph.image("a,b,:eq,:sum,(,name,),:by", false)
``` | |
| 1    | ```scala
graph.image("2", false)
``` | ```scala
graph.image("a,b,:eq,:sum,(,name,),:by,2,:lw", false)
``` |

```
Expr: a,b,:eq,:sum,(,name,),:by,2,:lw

 In:
    2. a,b,:eq,:sum,(,name,),:by
    1. 2
Out:
    1. a,b,:eq,:sum,(,name,),:by,2,:lw
```
