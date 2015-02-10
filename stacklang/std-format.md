**Signature:** `pattern:String args:List -- str:String`

Format a string using a printf [style pattern]
(https://docs.oracle.com/javase/7/docs/api/java/util/Formatter.html).

**Examples**

```
Expr: foo%s,(,bar,),:format

 In:
    2. foo%s
    1. List(bar)
Out:
    1. foobar
```