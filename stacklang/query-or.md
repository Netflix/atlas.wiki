**Signature:** `Query Query -- Query`

Query expression that will match if either sub query matches.

**Examples**

```
Expr: :false,:false,:or

 In:
    2. :false
    1. :false
Out:
    1. :false
```

```
Expr: :false,:true,:or

 In:
    2. :false
    1. :true
Out:
    1. :true
```

```
Expr: :true,:false,:or

 In:
    2. :true
    1. :false
Out:
    1. :true
```

```
Expr: :true,:true,:or

 In:
    2. :true
    1. :true
Out:
    1. :true
```