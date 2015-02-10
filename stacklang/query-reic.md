**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] =~ /^v/i`.

> :warning: This operation requires a full scan and should be avoided it at all
possible.

**Examples**

```
Expr: a,b,:reic

 In:
    2. a
    1. b
Out:
    1. a,b,:reic
```

```
Expr: a,:reic

 In:
    1. a
Out:
IllegalStateException: no matches for word ':reic' with stack [String], candidates: [k:String v:String -- Query]
```