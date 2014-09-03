### What are the recommended naming conventions?

See [naming conventions](https://github.com/Netflix/spectator/wiki/Conventions).

### What aggregate functions are supported?

### What is the difference between aggregation and consolidation?

### How can I see the actual count?

All counters show a rate per second. Multiplication can be used to convert this to an averaged rate for some larger interval. For example:

```
name,requestsPerSecond,:eq,60,:mul,requestsPerMinute,:legend
``` 
