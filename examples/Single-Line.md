
## Single Line

Sample graph showing a single line representing the number of starts per second (SPS) for a cluster called `nccp-silverlight`.

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum
```

![6ae771f3.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/6ae771f3.png)


