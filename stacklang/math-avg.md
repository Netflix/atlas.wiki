**Signature:** `? -- ?`

Shorthand equivalent to writing: `:dup,:sum,:swap,:count,:div`

**Examples**

```
Expr: a,b,:eq,(,name,),:by,:avg

 In:
    1. a,b,:eq,:sum,(,name,),:by
Out:
    1. a,b,:eq,:sum,a,b,:eq,:sum,(,name,),:by,:count,:div
```