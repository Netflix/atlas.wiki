> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ Examples

Occasionally it is useful to show a graph, but the exact values need to be suppressed. This can
be useful for communicating with external support or including in a presentation. To avoid showing
the actual values disable tick labels using `tick_labels=off` and either
[disable the legend](Legends#disable) or [disable the legend stats](Legends#disable-stats).

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend_stats=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-1w
  &tick_labels=off
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/6689dfb2.png" alt="6689dfb2.png" width="786px" height="467px"/>


If you also want to suppress the time axis, then use the `only_graph` option:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &only_graph=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-1w
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/7f45b9bf.png" alt="7f45b9bf.png" width="700px" height="305px"/>
