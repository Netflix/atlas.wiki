**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] > v`.

**Examples**

```
Expr: a,b,:gt

 In:
    2. a
    1. b
Out:
    1. a,b,:gt
```

```
Expr: a,:gt

 In:
    1. a
Out:
NumberFormatException: For input string: "a"
```