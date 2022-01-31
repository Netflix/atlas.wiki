> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

The stack language provides some basic techniques to convert an input line into a set of signals
that can be used to trigger and visualize alert conditions. This section assumes a familiarity
with the stack language and the [alerting philosophy](Alerting-Philosophy)

## Threshold Alerts

To start we need an input metric. For this example the input will be a sample metric showing
high CPU usage for a period:

<pre>
/api/v1/graph?
  e=2012-01-01T07:00
  &h=100
  &l=0
  &q=
    nf.app,alerttest,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    name,ssCpuUser,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>
  &s=e-3h
  &tz=UTC
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/0131554b.png" alt="0131554b.png" width="786px" height="221px"/>


Lets say we want to trigger an alert when the CPU usage goes above 80%. To do that simply use the
[:gt](math-gt) operator and append `80,:gt` to the query:

<pre>
/api/v1/graph?
  e=2012-01-01T07:00
  &h=100
  &l=0
  &q=
    nf.app,alerttest,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    name,ssCpuUser,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    80,<a href="https://github.com/Netflix/atlas/wiki/math-gt">:gt</a>
  &s=e-3h
  &tz=UTC
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/9148c236.png" alt="9148c236.png" width="786px" height="221px"/>


The result is a _signal line_ that is non-zero, typically 1, when in a triggering state and zero
when everything is fine.

## Dampening

Our threshold alert above will trigger if the CPU usage is ever recorded to be above the
threshold. Alert conditions are often combined with a check for the number of occurences. This
is done by using the [:rolling-count](stateful-rolling-count) operator to get a line showing
how many times the input signal has been true withing a specified window and then applying a
second threshold to the rolling count.

<table>
<tr>
<td>Input</td>
<td>Rolling count</td>
<td>Dampened signal</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/e5b60bdc.png" alt="e5b60bdc.png" width="210px" height="100px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/58f2bc81.png" alt="58f2bc81.png" width="210px" height="100px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/2e9c047c.png" alt="2e9c047c.png" width="210px" height="100px"/></td>
</tr>
<tr>
<td><pre>
nf.app,alerttest,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
name,ssCpuUser,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
<a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
<a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
80,<a href="https://github.com/Netflix/atlas/wiki/math-gt">:gt</a>
</pre></td>
<td><pre>
nf.app,alerttest,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
name,ssCpuUser,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
<a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
<a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
80,<a href="https://github.com/Netflix/atlas/wiki/math-gt">:gt</a>,
<b>5,<a href="https://github.com/Netflix/atlas/wiki/stateful-rolling‐count">:rolling-count</a></b>
</pre></td>
<td><pre>
nf.app,alerttest,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
name,ssCpuUser,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
<a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
<a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
80,<a href="https://github.com/Netflix/atlas/wiki/math-gt">:gt</a>,
5,<a href="https://github.com/Netflix/atlas/wiki/stateful-rolling‐count">:rolling-count</a>,
<b>4,<a href="https://github.com/Netflix/atlas/wiki/math-gt">:gt</a></b>
</pre></td>
</tr>
</table>

## Visualization

A signal line is useful to tell whether or not something is in a triggered state, but can
be difficult for a person to follow. Alert expressions can be visualized by showing the
input, threshold, and triggering state on the same graph.

<pre>
/api/v1/graph?
  e=2012-01-01T07:00
  &h=100
  &l=0
  &q=
    nf.app,alerttest,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    name,ssCpuUser,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    80,<a href="https://github.com/Netflix/atlas/wiki/std-2over">:2over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-gt">:gt</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-vspan">:vspan</a>,
    40,<a href="https://github.com/Netflix/atlas/wiki/style-alpha">:alpha</a>,
    triggered,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-rot">:rot</a>,
    input,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-rot">:rot</a>,
    threshold,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-rot">:rot</a>
  &s=e-3h
  &tz=UTC
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/22d1edb2.png" alt="22d1edb2.png" width="786px" height="333px"/>


## Summary

You should now know the basics of crafting an alert expression using the stack language. Other
topics that may be of interest:

* [Alerting Philosophy](Alerting-Philosophy): overview of best practices associated with alerts.
* [Stack Language Reference](Stack-Language-Reference): comprehensive list of avialable operators.
* [DES](DES): double exponential smoothing. A technique for detecting anomalies in normally clean
  input signals where a precise threshold is unknown. For example, the requests per second hitting
  a service.
