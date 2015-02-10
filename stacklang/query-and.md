**Signature:** `Query Query -- Query`

Query expression that will match iff both sub queries match.

**Examples**

```
Expr: :false,:false,:and

 In:
    2. :false
    1. :false
Out:
    1. :false
```

```
Expr: :false,:true,:and

 In:
    2. :false
    1. :true
Out:
    1. :false
```

```
Expr: :true,:false,:and

 In:
    2. :true
    1. :false
Out:
    1. :false
```

```
Expr: :true,:true,:and

 In:
    2. :true
    1. :true
Out:
    1. :true
```