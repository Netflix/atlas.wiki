**Signature:** `items:List f:List -- List(f(items[0]) ... f(items[N]))`

Create a new list by applying a function to all elements of a list.

**Examples**

```
Expr: (,a%s,b%s,),(,(,.netflix.com,),:format,),:map

 In:
    2. List(a%s, b%s)
    1. List((, .netflix.com, ), :format)
Out:
    1. List(a.netflix.com, b.netflix.com)
```