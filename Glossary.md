
### Metric

A conceptual measurement such as cpu usage or requests per second. A metric will usually end up getting reported as a set of time series, for example a cpu usage time series for each node.  

### Time Series

Metadata plus a set of data points reported at a regular interval. In Atlas the metadata is a set of string key value pairs called tags. A data point is a pair consisting of a timestamp and value. For Atlas the value is typically a double. 

### Aggregation Function

Combines a set of time series into a single time series.

### Consolidation Function

Converts a time series from a primary step size to a larger step size that is a multiple of the primary. For example, if you have a time series with data points each minute and you want a time series with data points every 5 minutes.

In most cases you won't use a consolidation function directly. The system will automatically apply consolidation to ensure there is at least one pixel per datapoint on the rendered images.

### Normalization

In Atlas this usually refers to normalizing data points to step boundaries.