
```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-.*,:re,
    :and,
    :sum,
    (,nf.cluster,),:by,
    $nf.cluster,:legend
  &stack=1
```

![a383437d.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/a383437d.png)


