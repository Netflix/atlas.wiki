**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] =~ /^v/`.

> :warning: Regular expressions without a clear prefix force a full scan and should be
avoided.

**Examples**

```
Expr: a,b,:re

 In:
    2. a
    1. b
Out:
    1. a,b,:re
```

```
Expr: a,:re

 In:
    1. a
Out:
IllegalStateException: no matches for word ':re' with stack [String], candidates: [k:String v:String -- Query]
```