Atlas is the system Netflix uses to manage dimensional time-series data for near real-time
operational insight. It was primarily created to address issues with scale and query capability
in the previous system.

# History

In May of 2011, Netflix was primarily using a home grown solution called Epic that was a combination of perl CGI scripts, RRDTool, and MySQL. We were tracking around 2M distinct time series and the monitoring system was regularly failing to keep up with the volume of data. In addition there were a number of trends in the company required a drastic increase in metric volume:

* Rolling pushes to Red/Black deployments.
* Leveraging auto-scaling on large clusters. Netflix has always used auto-scaling groups in AWS, but initially most were configured with fixed size and just used as a group and to replace instances.
* Expansion internationally into Latin America and Europe. This led to an increase in the number of countries being tracked for key metrics and for Europe it was the first move into additional AWS regions. With additional regions we also wanted to have better isolation so a problem with monitoring in one region would not impact another, but at the same time have a mechanism to provide a global view if needed.

Since that time the metric volume has continued to grow

![Number of metrics](http://netflix.github.io/atlas/images/wiki/atlas_number_of_metrics.svg)

# Requirements

To replace 

* Preserve existing functionality
* Scale
* Query explicitly based on dimensions
* Primary retention only needed for about 2 weeks

## Preserve functionality

Epic did a number of things really well that we didn't want to lose when transitioning. In particular 

* Normalization and consolidation
* Flexible legends that scale independently of the chart
* Math, especially handling of NaN values representing no data
* Holt-Winters used for alerting
* Visualization options
* Deep linking

Many of these are capabilities that are provided by the RRDTool library Epic was using, but most alternatives we looked at fell short in these categories.

## Scale

As indicated in the history section, metrics volume was growing and we needed a system that could keep up. However we also wanted to scale in terms of the number of 

## Dimensionality

This is a decision that was made because users were already doing it in ways that were hard to support. Epic only support a simple name with some special case system dimensions of cluster and node. Many users were creating names like:

```
com.netflix.eds.nccp.successful.requests.uiversion.nccprt-authorization.devtypid-101.clver-PHL_0AB.uiver-UI_169_mid.geo-US
```

That breaks down to:

| *Key* | *Value* |
|-------|---------|
| name  | com.netflix.eds.nccp.successful.requests.uiversion |
| nccprt | authorization |
| devtypid | 101 |
| clver | PHL_0AB |
| uiver | UI_169_mid |
| geo | US |

Since it was all mangled into a name with different conventions by team, users would have to resort to complex regular expressions to try and slice/dice the data based on the dimensions.

## Retention

![Query hierarchy](http://netflix.github.io/atlas/images/wiki/atlas_req_time_ranges.svg)

# Query Layer

![Query hierarchy](http://netflix.github.io/atlas/images/wiki/atlas_query_hierarchy.svg)


# 