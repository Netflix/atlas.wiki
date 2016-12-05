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
<b>5,<a href="https://github.com/Netflix/atlas/wiki/stateful-rolling-count">:rolling-count</a></b>
</pre></td>
<td><pre>
nf.app,alerttest,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
name,ssCpuUser,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
<a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
<a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
80,<a href="https://github.com/Netflix/atlas/wiki/math-gt">:gt</a>,
5,<a href="https://github.com/Netflix/atlas/wiki/stateful-rolling-count">:rolling-count</a>,
<b>4,<a href="https://github.com/Netflix/atlas/wiki/math-gt">:gt</a></b>
</pre></td>
</tr>
</table>

## Example Application

All of the sample alerts in this document will be based off a simple example application. The application consists of two clusters:

1. `www`: a stateless web server cluster that processes HTTP requests.
2. `database`: a stateful cluster used by the `www` cluster.

For this example, `server.requests` is the number of requests per second hitting the `www` server. It has a `status` dimension which can be used to break down the requests by the HTTP status code.

## Threshold Alerts

### Single line

A simple alert consists of comparing an input signal with a threshold and in some cases checking for a certain number of occurrences before triggering. Suppose that our base query is:

```
nf.cluster,www,:eq,
name,server.requests,:eq,:and,
status,(,4xx,5xx,),:in,:and,
:sum,
errors,:swap,:set
```

TODO: sample chart

This query creates a line showing the number of errors, 4xx or 5xx status code, per second across all instances of cluster `www`. To convert this into a signal line that indicates a problem has occurred we can use one of the comparison operators like [[:gt|Stack-Language-Reference#gt-1]].

```
errors,:get,4,:gt
```

This expression creates a line that is 1 for intervals where the number of errors per second is greater than 4 and 0 for intervals where it is less than or equal to 4. 

TODO: sample chart

### Signal and Visualization



### Multiple line

### Number of Occurrences

## Trend Deviation Alerts

### Trend

### DES

The values of alpha and beta that i have settled on are categorized by "smoothed signal response time", from fast to slow. fast response will adapt to changing levels in the underlying signal quickly, slow will adapt ... slowly. 
fast:  alpha=0.1, beta=0.02
slower: alpha=0.05, beta=0.03
slow: alpha=0.03, beta=0.04
These values for alpha and beta reduce the oscillations in the smoothed signal.

### Week over Week

## Outlier Alerts

## Examples

* Request errors (client, server, regular noise)
* Cache age, ignore OOS nodes
* Stale cache getting updated 