**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] == v`.

**Examples**

```
Expr: a,b,:eq

 In:
    2. a
    1. b
Out:
    1. a,b,:eq
```

```
Expr: a,:eq

 In:
    1. a
Out:
IllegalStateException: no matches for word ':eq' with stack [String], candidates: [k:String v:String -- Query]
```