
There are currently two scales that can be used for an axis:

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

![a5863ef3.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/a5863ef3.png)


## Multi Zone

The `tz` parameter can be specified multiple times in which case one X-axis will be shown per
zone. Start and end times will be based on the first time zone listed.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>
  &tz=US/Eastern
  &tz=US/Pacific
  &tz=UTC
</pre>

![6dad8644.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/6dad8644.png)


## Daylight Savings Time

<pre>
/api/v1/graph?
  e=2015-11-01T08:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>
  &s=e-1w
  &tz=UTC
  &tz=US/Pacific
</pre>

![b5c85de7.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/b5c85de7.png)


<pre>
/api/v1/graph?
  e=2015-11-01T08:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>
  &s=e-12h
  &tz=UTC
  &tz=US/Pacific
</pre>

![01f9c4a9.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/01f9c4a9.png)
