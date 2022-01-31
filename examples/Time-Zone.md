> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ Examples

Examples for specifying the time zone:

* [Single Zone](#single-zone)
* [Multi Zone](#multi-zone)
* [Daylight Savings Time](#daylight-savings-time)

## Single Zone

Most graphs will only show a single time zone. By default the zone is `US/Pacific`. To set to
another zone such as `UTC` use the `tz` query parameter:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>
  &tz=UTC
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/a5863ef3.png" alt="a5863ef3.png" width="786px" height="421px"/>


## Multi Zone

The `tz` parameter can be specified multiple times in which case one X-axis will be shown per
zone. Start and end times will be based on the first time zone listed.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>
  &s=e-2d
  &tz=US/Eastern
  &tz=US/Pacific
  &tz=UTC
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/7d446887.png" alt="7d446887.png" width="786px" height="467px"/>


## Daylight Savings Time

If using a time zone that changes for daylight savings time, then you will see duplicate or missing
hours on the time axis labels during the transition period. For example, a duplicate hour:

<pre>
/api/v1/graph?
  e=2015-11-01T08:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>
  &s=e-12h
  &tz=UTC
  &tz=US/Pacific
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/01f9c4a9.png" alt="01f9c4a9.png" width="786px" height="444px"/>


A missing hour:

<pre>
/api/v1/graph?
  e=2015-03-08T08:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>
  &s=e-12h
  &tz=UTC
  &tz=US/Pacific
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/63e02f80.png" alt="63e02f80.png" width="786px" height="444px"/>


If looking at a longer time frame, then it can also throw off the alignment so ticks will not
be on significant time boundaries, e.g.:

<pre>
/api/v1/graph?
  e=2015-11-05T08:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>
  &s=e-1w
  &tz=UTC
  &tz=US/Pacific
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/59629a79.png" alt="59629a79.png" width="786px" height="444px"/>
