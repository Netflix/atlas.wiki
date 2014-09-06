

### Metric

A conceptual measurement such as cpu usage or requests per second. A metric will usually end up getting reported as a set of time series, for example a cpu usage time series for each node.  

### Time Series

Meta data plus a set of data points reported at a regular interval. In atlas the meta data is a set of string key value pairs called tags. A data point is a pair with a timestamp and value. For atlas the value is typically a double. 

### Aggregation Function

Combines a set of time series into a single time series.

### Consolidation Function

Converts a time series with a step size of `S` to a time series with a step size of `N * S` where `N` is an integer greater than 1. For example, if you have a time series with datapoints each minute and you want a time series with datapoints every 5 minutes.

In most cases you won't use a consolidation function directly. The system will automatically apply consolidation to ensure there is at least one pixel per datapoint on the rendered images.

### Normalization

In Atlas this usually refers to normalizing data points to step boundaries.