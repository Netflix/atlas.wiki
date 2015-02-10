**Signature:** `k:String -- Query`

Query expression that matches time series with `tags.contains(k)`.

**Examples**

```
Expr: a,:has

 In:
    1. a
Out:
    1. a,:has
```

```
Expr: ,:has

 In:

Out:
IllegalStateException: no matches for word ':has' with stack [], candidates: [k:String -- Query]
```