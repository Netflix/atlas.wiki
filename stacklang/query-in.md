**Signature:** `k:String vs:List -- Query`

Query expression that matches time series with `vs.contains(tags[k])`.

**Examples**

```
Expr: a,(,b,c,d,),:in

 In:
    2. a
    1. List(b, c, d)
Out:
    1. a,(,b,c,d,),:in
```

```
Expr: a,(,b,),:in

 In:
    2. a
    1. List(b)
Out:
    1. a,b,:eq
```

```
Expr: a,(,),:in

 In:
    2. a
    1. List()
Out:
    1. :false
```

```
Expr: a,b,:in

 In:
    2. a
    1. b
Out:
IllegalStateException: no matches for word ':in' with stack [String,String], candidates: [k:String vs:List -- Query]
```