The stack langauge provides some basic techniques to convert an input line into a set of signals that can be used to trigger and visualize alert conditions. This section assumes a familiarity with the stack language.

## Guidelines

* Keep it simple (KISS principle). As expressions become more complicated they are much harder to reason about and it is much harder to ensure it will work properly. 
* Check for measured failure rather than a lack of success. Consider a simple example where there are metrics tracking the number of requests hitting a server that can be broken down into a binary status of success or failure. 

## Threshold Alerts

A simple alert consists of comparing an input signal with a threshold and in some cases checking for a certain number of occurrences before triggering. Suppose that our base query is:

```
nf.cluster,foo,:eq,
name,server.requests,:eq,:and,
status,(,4xx,5xx,),:in,:and,
:sum,
serverErrors,:legend
```

For this example, `server.requests` is the number of requests per second hitting the server. It has a `status` dimension which can be used to break down the requests by the HTTP status code. So the example query above creates a line showing the number of errors, 4xx or 5xx status code, per second across all instances of cluster `foo`. 

### Signal and Visualization

### Single line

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
