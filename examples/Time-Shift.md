
## Time Shift

A common use-case is to compare a given line with a shifted line to compare week-over-week or day-over-day. 

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum,
    :dup,
    1w,:offset
```

![d257131e.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/d257131e.png)


The `$(atlas.offset)` variable can be used to show the offset in a custom legend:

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum,
    :dup,
    1w,:offset,
    :list,
    (,$nf.cluster (offset=$atlas.offset),:legend,
    ),:each
```

![94373b2a.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/94373b2a.png)


