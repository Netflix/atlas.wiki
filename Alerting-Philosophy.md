It is recommended for all alerts to adhere to the follow guidelines:

1. [Keep conditions simple](#keep-it-simple).
2. [Alerts should be actionable](#actionable-alerts).
3. [Check for measured failure on critical paths](#check-for-measured-failure) rather than a lack of success.
4. [Alerts should not have special cases](#avoid-special-cases) for routine maintenance.
5. [Consider how the alert check can fail](#think-about-failure).
 
## Keep It Simple

When an alert triggers, it should be easy to understand why. Similarly, if an alert doesn't fire it should be easy to check and see what happened. The more complicated an alert condition is the harder it becomes to understand and debug. 

It is recommended to try and keep alert rules as a simple expression with a threshold and number of occurrences. So a sample rule would be something like:

```
CPU Usage > 80% for at least 5 minutes
``` 

Combining multiple signals should be done only if necessary to improve the effectiveness. For example, what is an appropriate threshold for the number of requests that have error responses? It can be more effective to define the threshold as a percentage of overall requests:

```
(Num Errors / Num Total) > 0.01 for at least 5 minutes
```

As a general rule bias towards simplicity. If you find yourself creating more and more complex expressions stop and think about why that complexity is needed. Are there other signals that are would be easier to use? Can the application and how it is reporting be changed so it is easier to diagnose? 

## Actionable Alerts

If an alert fires and sends a notification to users, someone should be motivated to investigate the problem. Alerts that are noisy or not actionable train people to ignore or filter out alert notifications. 

For cases where the response to an alert can be automated, such as terminating a bad instance, it shouldn't send out a notification unless there is a failure to perform the action. Use dashboards or reporting tools if you are looking for a summary of how a cluster is behaving, don't try to do it via alert notifications.

Another critical aspect is that it should be checking something important. To setup effective alerts you need to understand the application and have ways to detect failures for critical functionality. Avoid general system type alerts that won't be investigated. For example, should you alert on high CPU usage? If you have done squeeze testing and you have information to indicate how CPU usage impacts the application, then it can be useful and provide a way to learn a problem is coming before it impacts clients of the service.  

## Check for Measured Failure

It is better to check for failures rather than to try and trigger based on an absence of information or a reduction in the amount of success.

### Absence of information

A typical example of this is some process that happens over a longer time period. For example, suppose we have an app that updates a cache of metadata information once a day and it takes about an hour to refresh the data. It is not recommended to send some event on success and configure alerts based on an absence of such an event for some amount of time. Design the signals so you have a clear way to understand what is going on and alert if there is a problem.

In our example this can easily be done with a gauge that reports the loading time and a gauge that reports the age of the cache.

### Reduction in success

Lets say we have a server that is taking traffic and we want to know if users are seeing problems, how should we go about it? It is often tempting to look for things like a drop in the number of successful requests as this can be a generic catch all for any sort of problem.

However, alerts of this sort are inherently noisy. How do you know what the number of requests should be? While there are various schemes for trying to predict the behavior, you should expect to spend a lot of time on tuning for these to be effective, i.e., not too noisy but actually catches real issues. Further, these schemes cannot differentiate between problems for the service and unrelated drops such as a client having problems and failing to make the request in the first place.

Be honest with yourself and if you're not going to actually investigate when the alerts fire and invest in the tuning and maintenance, just avoid this type of alert altogether. 

A better approach is to alert on the number of failures you are seeing from a service. Thresholds can often be determined automatically by looking at the percent of all requests that are failures. For middle tier services it is also quite likely that data from the clients can be used to see a percentage of failure from a client perspective rather than or in addition to the server side view. 

## Avoid Special Cases

Alerts shouldn't have to be tuned or suppressed during regular maintenance such as replacing instance or doing deployments. As a simple example, consider an alert on the rate of failures. The general assumption would be that a deployment should not be noticed by clients and therefore the alert is still relevant. Alerts that are actionable and look for measured failure tend to work well. If a new instance is coming up a lack of activity will mean a lack of failures until traffic is being received. At that time if there are failures they should be noticed.

### Startup behavior

What about different behavior during startup? Consider some examples for an app that has a long initialization of around 20 minutes or so before it can take traffic:

* Discovery service state during initialization.
* Healthcheck failures during initialization.
* Performance may be different while starting. Say the CPU usage is high while initializing but stabilizes and shouldn't be high during normal operation.

For a discovery service like [Eureka](https://github.com/Netflix/eureka), the duration of time shouldn't be an issue because the state clearly indicates if it is STARTING vs DOWN.

If the healthcheck is used for a load balancer the decision for sending traffic should be fairly sensitive to minimize impact for users. The bigger concern is the number of occurrences for healthcheck failures before triggering automated actions like terminating an instance. An important distinction here is why the healthcheck failed, in particular, did it return but with a non-200 response or failed due to something like a connection timeout. 

The healthcheck logic should be tied to the Eureka heart beat so that if the healthcheck is failing due to a non-200 response, the discovery state should be DOWN after initialization is complete. So for those examples an alert would check for num occurrence on the DOWN state which will not trigger for the STARTING state used during initialization. 

For the second case you would need to check for a disparity between the published discovery state and the healthcheck state:

```
(DiscoveryStatus is UP) AND (Healthcheck != 200) for N minutes
```  

Note, unless you really need to do this it is probably better to just look at the healthcheck and have the num occurrences set to be longer than the typical startup time.

For the CPU example, first reconsider whether general system check alerts are actually useful. Is it going to help you catch a real problem and be investigated when it triggers? If not, don't setup an alert on CPU and rely on alerts that check for failures on the critical path.

If it is useful and you have squeeze testing results or other information so you know when a proxy metric like CPU actually indicates a problem, then you can configure it restricted with some signal that indicates the status. However, keep in mind that not all systems will allow complex expressions. For example, if you are auto-scaling will you be able to send the data such that it doesn't incorrectly skew the alarm? The more signals that are combined the harder it is to understand the alert and the more likely it is to fail in unexpected ways. Before adding more layers of duct tape think hard about the application and if you can change it to be easier to monitor and diagnose.

### Deployments

At Netflix, a common deployment model is red/black. In this model a new auto-scaling group the same size as the exiting one will be created, traffic will transition over, and eventually the old auto-scaling group will be deleted.  This can create false alarms if you haven't thought about the signals being used when crafting alerts.

The most common problem is around the use of averages. For example, the average request rate will drop if half if a new group comes up and you are aggregating across the cluster consisting of both the old and new auto-scaling groups. If you follow other advice this usually won't be a problem. The recommended alert would be looking at the failure rate seen by clients of the service which should be a sum across the cluster, not an average. If the deployment is going well the overall failure rate seen by clients shouldn't be impacted. 

Another example is latency measurements. How can you tell the average latency across the cluster? Rather than try to special case or exclude the new group of instances, define the signal based on the actual activity seen. If there is no activity it will not impact the signal. For example libraries like spectator send an totalTime and count measurement separately to the backends. This allows the average to be computed using a simple sum aggregate with division:

```
Sum(totalTime per instance in cluster) / Sum(count per instance in cluster)
```

Instances that are not receiving traffic will not contribute anything to the sums.

## Think About Failure

An effective alert needs to be able to fire when there is a problem. However, when problems occur it is possible that the problem will also impact the underlying data or mechanisms used to detect issues for the alert. It is worthwhile to spend some time thinking a little about the 

### How can signals fail?

The simplest area to think about is what is collecting and reporting the data. For example if data is being reported by the plugin running in the application it won't work if the application is hosed or cannot start. It is recommended to have some basic alerts using data and mechanisms that will fail independently from the application. At Netflix this is typically conditions checking:

* The healthcheck is responding with 200. This signal indicates that a remote system was able to connect and query the application healthcheck. So the application is running and inbound traffic made it in.
* The application is registered with Eureka. Eureka uses a heartbeat mechanism so checking the registration tells you the application is running and is able to successfully send the heartbeat request.

The metric data for those signals comes from a separate poller application. If these succeed, then the application should be at least healthy enough that alerts from data local to the instance should be working.

### Alerting scopes

At Netflix alert expressions for Atlas can be checked in three places:

* Backend: alerts checked against the main backend server.
* Plugin: alerts are checked by the plugin running on the instance.
* Poller: alerts are checked by a poller service that collects data about instances.

In practice, for a given application the alerting scopes look like:

![Alerting scopes](http://netflix.github.io/atlas/images/wiki/atlas_alerting_scopes.svg)

Alerting scopes can be used to provide some level of redundancy with different failure modes, for example failure rate could be checked agains the server stats and the client stats. Further, it is recommended to check alerts as close as possible to where the data is initially measured and collected. In other words it is better to check the alerts on the plugin or poller rather than against the backend. The advantages:

* Lower mean-time to detect (MTTD). Data going to the backend server has to go through several layers, allow time for data from all nodes to arrive, indexing, etc. Alerts checked locally using the plugin or poller will get checked as data is being published and so can trigger at the same time that data would hit the first step in the backend data pipeline.
* More robust to failure. When there are problems with the monitoring backends, server side alerts won't work or may have incorrect or partial data. Alerts checked locally on the plugin are immune to all problems off the instance other than being able to forward to the alert server. If the plugin or the instance it is running in are having issues it is likely that problems for the local alert check would also impact publishing so server side alerts are not likely to provide a better view. Also, keep in mind that for most middle tier services the alert can be checked on the instances that call the service and thus can still fire if the instance is hosed. High level instance health can be verified by an alert checked on the poller.
* Scales better as the amount of data and number of alerts increases. Many alerts, in particular if checked per node, require expensive queries to run on the backends. By checking alert using the plugin, the computation is spread out so each node is checking the alerts for that instance. 

So why not check all alerts on the client or poller? The primary disadvantages:

* Client and poller scopes can only use data that is available at that location. For a client that means only the data that is reported by the plugin on that instance. For the poller it means only data about health checks, discovery, and system stats from SNMP. 
* Data cannot be aggregated across nodes for the cluster. This can make it harder to do things like outlier detection using a cluster level aggregate as a baseline. However, keep in mind that for middle-tier services there is often an option to check on the plugin for the client.