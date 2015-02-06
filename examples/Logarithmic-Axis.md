
Linear axis:

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :dup,
    :sum,
    :swap,
    :count,
    :over,
    :over,
    :div,
    average,:legend,
    :rot,
    sum,:legend,
    :rot,
    count,:legend
```

![f177a5ec.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/f177a5ec.png)


Add `o=1` to set axis to logarithmic:

```
/api/v1/graph?
  e=2012-01-01T00:00
  &o=1
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :dup,
    :sum,
    :swap,
    :count,
    :over,
    :over,
    :div,
    average,:legend,
    :rot,
    sum,:legend,
    :rot,
    count,:legend
```

![6484015b.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/6484015b.png)


