1. Keep conditions simple.
2. Alerts should be actionable.
3. Check for failure on critical paths rather than a lack of success.
4. Alerts should not have special cases for routine maintenance.
5. Check the alert as close to the measurement site as possible.

## Keep it simple

The more complicated an alert condition is the harder it is to understand why it fired.  

## Actionable alerts

If an alert fires, someone should be motivated to investigate the problem. Alerts that are noisy or tend to be ignored are bad and train people to ignore or filter out alerts. If the response to an alert can be automated, for example terminating a bad instance, shouldn't send out a notification unless there is a failure to perform the action. Use dashboards or reporting tools if you are looking for a summary of how a cluster is behaving, don't try to do it via alert notifications.

## Check for failure

It is better to check for failures rather than to try and trigger based on an absence of information or a reduction in the amount of success.

### Absence of information

A typical example of this is some process that happens over a longer time period. For example, suppose we have an app that updates a cache of metadata information once a day and it takes about an hour to refresh the data. 

### Reduction in success

Lets say we have a simple server that is taking traffic and we want to know if users are seeing problems, how should we go about it? It is often tempting to look for things like a drop in the number of requests. However:

* Alerts of this sort are inherently noisy. How do you know what the number of requests should be? While there are various schemes for trying to predict the behavior, these schemes will often pick up issues that are completely unrelated to the specific application.

