
Graph with a custom title, y-axis label, and suppressed legend.

```
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :avg,
    avg sps for silverlight,:legend
  &s=e-1w
  &title=Silverlight SPS
  &ylabel=Starts per second
```

![0a8af54a.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/0a8af54a.png)


