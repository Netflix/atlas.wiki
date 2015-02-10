ignature:** `TimeSeriesExpr String -- StyleExpr`

The width of the stroke used when drawing the line.

**Examples**

| Pos  | Input      | Output     | 
|------|------------|------------|
| 2    | ```wiki.script
graph.image("a,b,:eq,:sum,(,name,),:by", false)
``` | |
| 1    | ```wiki.script
graph.image("2", false)
``` | ```wiki.script
graph.image("a,b,:eq,:sum,(,name,),:by,2,:lw", false)
``` |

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
