**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] < v`.

**Examples**

```
Expr: a,b,:lt

 In:
    2. a
    1. b
Out:
    1. a,b,:lt
```

```
Expr: a,:lt

 In:
    1. a
Out:
NumberFormatException: For input string: "a"
```