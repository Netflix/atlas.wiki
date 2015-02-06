
```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    nf.cluster,nccp-silverlight,:eq,
    name,sps,:eq,
    :and,
    :sum,
    :dup,
    10000,:add,
    :area,
    400000ff,:color
```

![a5f7867c.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/a5f7867c.png)


```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    nf.cluster,nccp-silverlight,:eq,
    name,sps,:eq,
    :and,
    :sum,
    :dup,
    10000,:add,
    :area,
    40,:alpha
```

![c4246583.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/c4246583.png)


