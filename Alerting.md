The stack langauge provides some basic techniques to convert an input line into a set of signals that can be used to trigger and visualize alert conditions. This section assumes a familiarity with the stack language.

## Guidelines

* Keep it simple (KISS principle). As expressions become more complicated they are much harder to reason about and it is much harder to ensure it will work properly. 
* Check for measured failure rather than a lack of success. Consider a simple example where there are metrics tracking the number of requests hitting a server that can be broken down into a binary status of success or failure. 

## Threshold Alerts

A simple alert consists of comparing an input signal with a threshold and in some cases checking for a certain number of occurrences before triggering.

### Signal and Visualization

### Single line

### Multiple line

### Number of Occurrences

## Trend Deviation Alerts

### Trend

### DES

### Week over Week

## Outlier Alerts

## Examples

* Request errors (client, server, regular noise)
* Cache age, ignore OOS nodes
* Stale cache getting updated 
