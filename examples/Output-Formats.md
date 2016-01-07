The following output formats are supported by default for [graphing](Graph):

* [png](#png)
* [csv](#csv)
* [txt](#txt)
* [json](#json)
* [std.json](#std.json)
* [stats.json](#stats.json)

## png

This is the default and creates a PNG image for the graph.

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &format=png
  &q=
    hourOfDay,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>
  &s=e-5m
  &tz=UTC
</pre>

![95dc3644.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/95dc3644.png)


## csv

Comma separated value output.

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &format=csv
  &q=
    hourOfDay,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>
  &s=e-5m
  &tz=UTC
</pre>

```
"timestamp","hourOfDay","minuteOfHour"
2012-01-01T08:56:00Z,8.000000,56.000000
2012-01-01T08:57:00Z,8.000000,57.000000
2012-01-01T08:58:00Z,8.000000,58.000000
2012-01-01T08:59:00Z,8.000000,59.000000
2012-01-01T09:00:00Z,9.000000,0.000000

```


## txt

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &format=txt
  &q=
    hourOfDay,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>
  &s=e-5m
  &tz=UTC
</pre>

```
"timestamp"	"hourOfDay"	"minuteOfHour"
2012-01-01T08:56:00Z	8.000000	56.000000
2012-01-01T08:57:00Z	8.000000	57.000000
2012-01-01T08:58:00Z	8.000000	58.000000
2012-01-01T08:59:00Z	8.000000	59.000000
2012-01-01T09:00:00Z	9.000000	0.000000

```


## json

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &format=json
  &q=
    hourOfDay,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>
  &s=e-5m
  &tz=UTC
</pre>

```
{
  "start" : 1325408160000,
  "step" : 60000,
  "legend" : [ "hourOfDay", "minuteOfHour" ],
  "metrics" : [ {
    "atlas.offset" : "0w",
    "name" : "hourOfDay"
  }, {
    "atlas.offset" : "0w",
    "name" : "minuteOfHour"
  } ],
  "values" : [ [ 8.0, 56.0 ], [ 8.0, 57.0 ], [ 8.0, 58.0 ], [ 8.0, 59.0 ], [ 9.0, 0.0 ] ],
  "notices" : [ ]
}
```


## std.json

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &format=std.json
  &q=
    hourOfDay,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>
  &s=e-5m
  &tz=UTC
</pre>

```
{
  "start" : 1325408160000,
  "step" : 60000,
  "legend" : [ "hourOfDay", "minuteOfHour" ],
  "metrics" : [ {
    "atlas.offset" : "0w",
    "name" : "hourOfDay"
  }, {
    "atlas.offset" : "0w",
    "name" : "minuteOfHour"
  } ],
  "values" : [ [ 8.0, 56.0 ], [ 8.0, 57.0 ], [ 8.0, 58.0 ], [ 8.0, 59.0 ], [ 9.0, 0.0 ] ],
  "notices" : [ ]
}
```


## stats.json

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &format=stats.json
  &q=
    hourOfDay,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>
  &s=e-5m
  &tz=UTC
</pre>

```
{
  "start" : 1325408160000,
  "end" : 1325408460000,
  "step" : 60000,
  "legend" : [ "hourOfDay", "minuteOfHour" ],
  "metrics" : [ {
    "atlas.offset" : "0w",
    "name" : "hourOfDay"
  }, {
    "atlas.offset" : "0w",
    "name" : "minuteOfHour"
  } ],
  "stats" : [ {
    "count" : 5,
    "avg" : 8.2,
    "total" : 41.0,
    "max" : 9.0,
    "min" : 8.0,
    "last" : 9.0
  }, {
    "count" : 5,
    "avg" : 46.0,
    "total" : 230.0,
    "max" : 59.0,
    "min" : 0.0,
    "last" : 0.0
  } ],
  "notices" : [ ]
}
```
