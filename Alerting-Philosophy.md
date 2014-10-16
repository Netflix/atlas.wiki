It is recommended for all alerts to adhere to the follow guidelines:

1. Keep conditions simple.
2. Alerts should be actionable.
3. Check for measured failure on critical paths rather than a lack of success.
4. Alerts should not have special cases for routine maintenance.
5. Check the alert as close to the measurement site as possible.
 
## Keep it simple

When an alert triggers, it should be easy to understand why. Similarly, if an alert doesn't fire it should be easy to check and see what happened. The more complicated an alert condition is the harder it becomes to understand and debug. 

It is recommended to try and keep alert rules as a simple expression with a threshold and number of occurrences. So a sample rule would be something like:

```
CPU Usage > 80% for at least 5 minutes
``` 

Combining multiple signals should be done only if necessary to improve the effectiveness. For example, what is an appropriate threshold for the number of requests that have error responses? It can be more effective to define the threshold as a percentage of overall requests:

```
(Num Errors / Num Total) > 0.01 for at least 5 minutes
```

As a general rule bias towards simplicity. If you find yourself creating more and more complex expressions it is likely worthwhile rethinking the application and how it is reporting so it can be more easily diagnosed. 

## Actionable alerts

If an alert fires and sends a notification to users, someone should be motivated to investigate the problem. Alerts that are noisy or not actionable train people to ignore or filter out alert notifications. 

For cases where the response to an alert can be automated, such as terminating a bad instance, it shouldn't send out a notification unless there is a failure to perform the action. Use dashboards or reporting tools if you are looking for a summary of how a cluster is behaving, don't try to do it via alert notifications.

## Check for measured failure

It is better to check for failures rather than to try and trigger based on an absence of information or a reduction in the amount of success.

### Absence of information

A typical example of this is some process that happens over a longer time period. For example, suppose we have an app that updates a cache of metadata information once a day and it takes about an hour to refresh the data. It is not recommended to send some event on success and configure alerts based on an absence of such an event for some amount of time. Design the signals so you have a clear way to understand what is going on and alert if there is a problem.

In our example this can easily be done with a gauge that reports the loading time and a gauge that reports the age of the cache.

### Reduction in success

Lets say we have a server that is taking traffic and we want to know if users are seeing problems, how should we go about it? It is often tempting to look for things like a drop in the number of successful requests as this can be a generic catch all for any sort of problem.

However, alerts of this sort are inherently noisy. How do you know what the number of requests should be? While there are various schemes for trying to predict the behavior, you should expect to spend a lot of time on tuning for these to be effective, i.e., not too noisy but actually catches real issues. Further, these schemes cannot differentiate between problems for the service and unrelated drops such as a client having problems and failing to make the request in the first place.

Be honest with yourself and if you're not going to actually investigate when the alerts fire and invest in the tuning and maintenance, just avoid this type of alert altogether. 

A better approach is to alert on the number of failures you are seeing from a service. Thresholds can often be determined automatically by looking at the percent of all requests that are failures. For middle tier services it is also quite likely that data from the clients can be used to see a percentage of failure from a client perspective rather than or in addition to the server side view. 

## Avoid special cases

## Check alerts early

At Netflix alert expressions for Atlas can be checked in three places:

* Server side: alerts checked against the main backend server.
* Client side: alerts are checked by the plugin running on the instance.
* Poller: alerts are checked by a poller service that collects data about instances.

It is recommended to check alerts as close as possible to where the data is initially measured and collected. In other words it is better to check the alerts on the client or poller rather than against the server. The advantages:

* Lower mean-time to detect (MTTD). Data going to the backend server has to go through several layers, allow time for data from all nodes to arrive, indexing, etc. Alerts checked locally on the client or poller will get checked as data is being published and so can trigger at the same time that data would hit the first step in the backend data pipeline.
* More robust to failure. When there are problems with the monitoring backends, server side alerts won't work or may have incorrect or partial data. Alerts checked locally on the client are immune to all problems off the instance other than being able to forward to the alert server. If the client or the instance it is running in are having issues it is likely that problems for the local alert check would also impact publishing so server side alerts are not likely to provide a better view. Also, keep in mind that for most middle tier services the alert can be checked on the instances that call the service and thus can still fire if the instance is hosed. High level instance health can be verified by an alert checked on the poller.
* Scales better as the amount of data and number of alerts increases. Many alerts, in particular if checked per node, require expensive queries to run on the backends. By checking alert on the clients, the computation is spread out so each node is checking the alerts for that instance. 

So why not check all alerts on the client or poller? The primary disadvantages:

* Client and poller scopes can only use data that is available at that location. For a client that means only the data that is reported by the plugin on that instance. For the poller it means only data about health checks, discovery, and system stats from SNMP. 
* Data cannot be aggregated across nodes for the cluster. This can make it harder to do things like outlier detection using a cluster level aggregate as a baseline.