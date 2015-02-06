
[Double exponential smoothing](http://www.itl.nist.gov/div898/handbook/pmc/section4/pmc433.htm)
(DES) is a simple technique for generating a smooth trend line from another time series. This
technique is often used to generate a dynamic threshold for alerting.

> :warning: Alerts on dynamic thresholds should be expected to be noisy. They are looking for strange behavior rather than an actual problem causing impact. Make sure you will actually spend the time to tune and investigate the alarms before using this approach. See the [alerting philosophy](Alerting-Philosophy) guide for more information on best practices.  

## Tuning

The [:des](Stack-Language-Reference#des) operator takes 4 parameters:

TimeSeriesExpr training:Int alpha:Double beta:Double

* An input time series
* `training` - the number of intervals to use for warming up before generating an output
* `alpha` - is a data smoothing factor
* `beta` - is a trend smoothing factor

### Alpha

Alpha is the data smoothing factor. A value of 1 means no smoothing. The closer the value gets to 0 the smoother the line should get. Example:

```
/api/v1/graph?
  l=0
  &q=
    :true,
    1200,:fadd,
    input,:legend,
    :true,
    10,1,1,:des,
    800,:fadd,
    alpha = 1,:legend,
    :true,
    10,0.1,1,:des,
    400,:fadd,
    alpha = 0.1,:legend,
    :true,
    10,0.01,1,:des,
    alpha = 0.01,:legend,
    :list,
    (,nf.cluster,alerttest,:eq,
    name,requestsPerSecond,:eq,
    :and,
    :cq,
    ),:each
  &s=e-2d
```

![d11fd279.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/d11fd279.png)


### Beta

Beta is a trend smoothing factor. Visually it is most apparent when alpha is small. Example with `alpha = 0.01`:

```
/api/v1/graph?
  l=0
  &q=
    :true,
    1200,:fadd,
    input,:legend,
    :true,
    10,0.01,1,:des,
    800,:fadd,
    beta = 1,:legend,
    :true,
    10,0.01,0.1,:des,
    400,:fadd,
    beta = 0.1,:legend,
    :true,
    10,0.01,0.01,:des,
    beta = 0.01,:legend,
    :list,
    (,nf.cluster,alerttest,:eq,
    name,requestsPerSecond,:eq,
    :and,
    :cq,
    ),:each
  &s=e-2d
```

![4fd334b8.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/4fd334b8.png)


## Recommended Values

It can be difficult to find appropriate values for the various parameters. If not tuned well DES tends to oscillate if there is a big change in the input. For example:

```
/api/v1/graph?
  e=2012-01-01T09:00
  &h=150
  &q=
    nf.cluster,alerttest,:eq,
    name,requestsPerSecond,:eq,
    :and,
    :sum,
    :dup,
    10,0.1,0.5,:des,
    0.9,:mul,
    :2over,
    :lt,
    :rot,
    $name,:legend,
    :rot,
    prediction,:legend,
    :rot,
    :vspan,
    60,:alpha,
    alert triggered,:legend
  &s=e-6h
  &tz=UTC
  &w=750
```

![fa5f443a.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/fa5f443a.png)

