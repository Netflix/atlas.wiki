
```
/api/v1/graph?
  e=2012-01-01T00:00
  &l=0
  &q=
    name,sps,:eq,
    nf.cluster,nccp-.*,:re,
    :and,
    :sum,
    (,nf.cluster,),:by,
    $nf.cluster,:legend
  &stack=1
  &u=500000
```

![0e0f9bf9.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/0e0f9bf9.png)


