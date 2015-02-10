**Signature:** `* -- List(*)`

Pop all items off the stack and push them as a list.

**Examples**

```
Expr: a,b,:list

 In:
    2. a
    1. b
Out:
    1. List(b, a)
```

```
Expr: ,:list

 In:

Out:
    1. List()
```