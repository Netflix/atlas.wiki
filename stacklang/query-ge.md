**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] >= v`.

**Examples**

```
Expr: a,b,:ge

 In:
    2. a
    1. b
Out:
    1. a,b,:ge
```

```
Expr: a,:ge

 In:
    1. a
Out:
NumberFormatException: For input string: "a"
```