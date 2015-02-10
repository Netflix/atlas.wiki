**Signature:** `Query -- Query`

Query expression that will match if the sub query doesn't match.

**Examples**

```
Expr: :false,:not

 In:
    1. :false
Out:
    1. :true
```

```
Expr: :true,:not

 In:
    1. :true
Out:
    1. :false
```