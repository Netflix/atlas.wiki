
The graphs for this example are not pinned to a fixed end time, so the default of now is used. The graph below is using the default timezone of `US/Pacific`:

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum,
    name,sps,:eq,
    nf.cluster,nccp-xbox,:eq,
    :and,
    :sum,
    :area
  &s=e-1d
```

![916d24ce.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/916d24ce.png)


Same graph, but with the timezone set to `UTC`:

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum,
    name,sps,:eq,
    nf.cluster,nccp-xbox,:eq,
    :and,
    :sum,
    :area
  &s=e-1d
  &tz=UTC
```

![b345b540.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/b345b540.png)


