**Signature:** `? -- ?`

Shorthand equivalent to writing: `:dup,:sum,:div,100,:mul`

**Examples**

```
Expr: a,b,:eq,(,name,),:by,:pct

 In:
    1. a,b,:eq,:sum,(,name,),:by
Out:
    1. a,b,:eq,:sum,(,name,),:by,a,b,:eq,:sum,:div,100.0,:const,:mul
```