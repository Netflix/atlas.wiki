> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/


> [[Home]] ▸ Stack Language Reference

Reference for operations available in the stack language. Operations can be browsed by
[category](#categories) or [alphabetically by name](#alphabetical-listing).

## Categories

### [std](Reference-std)


Standard operations for manipulating the stack.
      

### [query](Reference-query)


Query expression used to select a set of time series. For more information see the
[stack language tutorial](Stack-Language#query).
      

### [data](Reference-data)


Expression for how to get data from the underlying storage. This is the minimal set that
a storage layer would need to support. For more information see the
[stack language tutorial](Stack-Language#aggregation).
      

### [math](Reference-math)


Defines mathematical operators to transform or combine time series. The base set can be
supported in a global or online streaming context. For more information see the
[stack language tutorial](Stack-Language#math).
      

### [stateful](Reference-stateful)


Mathematical operations that require state, i.e., data from previous time intervals to
compute the result. May not be supported in all contexts.
      

### [filter](Reference-filter)


Mathematical operations that require all data across the time being considered to
compute. These are typically used for filtering after the fact. Only supported in a
global evaluation context.
      

### [style](Reference-style)


Applies presentation attributes to the data. For more information see the
[stack language tutorial](Stack-Language#presentation).
      



## Alphabetical Listing

Alphabetical listing of all operations. This can be useful if you know the name, but
are unsure of the category.

#### -rot

* [* a b -- b * a](std-‐rot)

#### 2over

* [? -- ?](std-2over)

#### abs

* [TimeSeriesExpr -- TimeSeriesExpr](math-abs)

#### add

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-add)

#### all

* [Query -- DataExpr](data-all)

#### alpha

* [TimeSeriesExpr String -- StyleExpr](style-alpha)

#### and

* [Query Query -- Query](query-and)
* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-and)

#### area

* [? -- ?](style-area)

#### avg

* [? -- ?](math-avg)

#### axis

* [TimeSeriesExpr String -- StyleExpr](style-axis)

#### by

* [af:AggregateFunction keys:List -- DataExpr](data-by)
* [TimeSeriesExpr keys:List -- TimeSeriesExpr](math-by)

#### call

* [? List -- ?](std-call)

#### cf-avg

* [AggregateFunction -- DataExpr](data-cf‐avg)

#### cf-max

* [AggregateFunction -- DataExpr](data-cf‐max)

#### cf-min

* [AggregateFunction -- DataExpr](data-cf‐min)

#### cf-sum

* [AggregateFunction -- DataExpr](data-cf‐sum)

#### clamp-max

* [TimeSeriesExpr Double -- TimeSeriesExpr](math-clamp‐max)

#### clamp-min

* [TimeSeriesExpr Double -- TimeSeriesExpr](math-clamp‐min)

#### clear

* [* -- <empty>](std-clear)

#### color

* [TimeSeriesExpr String -- StyleExpr](style-color)

#### const

* [Double -- TimeSeriesExpr](math-const)

#### count

* [Query -- DataExpr](data-count)
* [TimeSeriesExpr -- TimeSeriesExpr](math-count)

#### cq

* [Expr Query -- Expr](math-cq)

#### decode

* [TimeSeriesExpr String -- StyleExpr](style-decode)

#### delay

* [TimeSeriesExpr n:Int -- TimeSeriesExpr](stateful-delay)

#### depth

* [ -- N](std-depth)

#### derivative

* [TimeSeriesExpr -- TimeSeriesExpr](stateful-derivative)

#### des

* [TimeSeriesExpr training:Int alpha:Double beta:Double -- TimeSeriesExpr](stateful-des)

#### des-epic-signal

* [? -- ?](stateful-des‐epic‐signal)

#### des-epic-viz

* [? -- ?](style-des‐epic‐viz)

#### des-fast

* [? -- ?](stateful-des‐fast)

#### des-simple

* [? -- ?](stateful-des‐simple)

#### des-slow

* [? -- ?](stateful-des‐slow)

#### des-slower

* [? -- ?](stateful-des‐slower)

#### dist-avg

* [? -- ?](math-dist‐avg)

#### dist-max

* [? -- ?](math-dist‐max)

#### dist-stddev

* [? -- ?](math-dist‐stddev)

#### div

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-div)

#### drop

* [a -- ](std-drop)

#### dup

* [a -- a a](std-dup)

#### each

* [items:List f:List -- f(items[0]) ... f(items[N])](std-each)

#### eq

* [k:String v:String -- Query](query-eq)

#### fadd

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-fadd)

#### false

* [ -- Query](query-false)

#### fcall

* [? -- ?](std-fcall)

#### fdiv

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-fdiv)

#### filter

* [TimeSeriesExpr TimeSeriesExpr -- FilterExpr](filter-filter)
* [StyleExpr TimeSeriesExpr -- StyleExpr](style-filter)

#### fmul

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-fmul)

#### format

* [pattern:String args:List -- str:String](std-format)

#### freeze

* [* -- <empty>](std-freeze)

#### fsub

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-fsub)

#### ge

* [k:String v:String -- Query](query-ge)
* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-ge)

#### get

* [k -- vars[k]](std-get)

#### gt

* [k:String v:String -- Query](query-gt)
* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-gt)

#### has

* [k:String -- Query](query-has)

#### head

* [? -- ?](style-head)

#### in

* [k:String vs:List -- Query](query-in)

#### integral

* [TimeSeriesExpr -- TimeSeriesExpr](stateful-integral)

#### le

* [k:String v:String -- Query](query-le)
* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-le)

#### legend

* [TimeSeriesExpr String -- StyleExpr](style-legend)

#### limit

* [TimeSeriesExpr String -- StyleExpr](style-limit)

#### line

* [? -- ?](style-line)

#### list

* [* -- List(*)](std-list)

#### ls

* [TimeSeriesExpr String -- StyleExpr](style-ls)

#### lt

* [k:String v:String -- Query](query-lt)
* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-lt)

#### lw

* [TimeSeriesExpr String -- StyleExpr](style-lw)

#### map

* [items:List f:List -- List(f(items[0]) ... f(items[N]))](std-map)

#### max

* [Query -- DataExpr](data-max)
* [TimeSeriesExpr -- TimeSeriesExpr](math-max)

#### median

* [? -- ?](math-median)

#### min

* [Query -- DataExpr](data-min)
* [TimeSeriesExpr -- TimeSeriesExpr](math-min)

#### mul

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-mul)

#### named-rewrite

* [original:TimeSeriesExpr rewritten:TimeSeriesExpr name:String -- TimeSeriesExpr](math-named‐rewrite)

#### ndrop

* [aN ... a0 N -- aN](std-ndrop)

#### neg

* [TimeSeriesExpr -- TimeSeriesExpr](math-neg)

#### nip

* [? -- ?](std-nip)

#### nlist

* [aN ... a0 N -- aN List(aN-1 ... a0)](std-nlist)

#### not

* [Query -- Query](query-not)

#### offset

* [TimeSeriesExpr Duration -- TimeSeriesExpr](data-offset)
* [TimeSeriesExpr List -- StyleExpr](style-offset)

#### or

* [Query Query -- Query](query-or)
* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-or)

#### order

* [TimeSeriesExpr String -- StyleExpr](style-order)

#### over

* [a b -- a b a](std-over)

#### palette

* [TimeSeriesExpr String -- StyleExpr](style-palette)

#### pct

* [? -- ?](math-pct)

#### per-step

* [TimeSeriesExpr -- TimeSeriesExpr](math-per‐step)

#### percentiles

* [DataExpr percentiles:List -- Expr](math-percentiles)

#### pick

* [aN ... a0 N -- aN ... a0 aN](std-pick)

#### pow

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-pow)

#### random

* [ -- TimeSeriesExpr](math-random)

#### re

* [k:String v:String -- Query](query-re)

#### reic

* [k:String v:String -- Query](query-reic)

#### roll

* [aN ... a0 N -- aN-1 ... a0 aN](std-roll)

#### rolling-count

* [TimeSeriesExpr n:Int -- TimeSeriesExpr](stateful-rolling‐count)

#### rolling-max

* [TimeSeriesExpr n:Int -- TimeSeriesExpr](stateful-rolling‐max)

#### rolling-mean

* [TimeSeriesExpr n:Int minNumValues:Int -- TimeSeriesExpr](stateful-rolling‐mean)

#### rolling-min

* [TimeSeriesExpr n:Int -- TimeSeriesExpr](stateful-rolling‐min)

#### rolling-sum

* [TimeSeriesExpr n:Int minNumValues:Int -- TimeSeriesExpr](stateful-rolling‐sum)

#### rot

* [a ... b -- ... b a](std-rot)

#### s

* [TimeSeriesExpr s:String r:String -- StyleExpr](style-s)

#### sdes

* [TimeSeriesExpr training:Int alpha:Double beta:Double -- TimeSeriesExpr](stateful-sdes)

#### sdes-fast

* [? -- ?](stateful-sdes‐fast)

#### sdes-simple

* [? -- ?](stateful-sdes‐simple)

#### sdes-slow

* [? -- ?](stateful-sdes‐slow)

#### sdes-slower

* [? -- ?](stateful-sdes‐slower)

#### set

* [k v -- ](std-set)

#### sort

* [TimeSeriesExpr String -- StyleExpr](style-sort)

#### sqrt

* [TimeSeriesExpr -- TimeSeriesExpr](math-sqrt)

#### srandom

* [seed:Int -- TimeSeriesExpr](math-srandom)

#### sset

* [? -- ?](std-sset)

#### stack

* [? -- ?](style-stack)

#### stat

* [TimeSeriesExpr String -- FilterExpr](filter-stat)

#### stat-avg

* [ -- FilterExpr](filter-stat‐avg)

#### stat-avg-mf

* [? -- ?](filter-stat‐avg‐mf)

#### stat-last

* [ -- FilterExpr](filter-stat‐last)

#### stat-max

* [ -- FilterExpr](filter-stat‐max)

#### stat-max-mf

* [? -- ?](filter-stat‐max‐mf)

#### stat-min

* [ -- FilterExpr](filter-stat‐min)

#### stat-min-mf

* [? -- ?](filter-stat‐min‐mf)

#### stat-total

* [ -- FilterExpr](filter-stat‐total)

#### stddev

* [? -- ?](math-stddev)

#### sub

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](math-sub)

#### sum

* [Query -- DataExpr](data-sum)
* [TimeSeriesExpr -- TimeSeriesExpr](math-sum)

#### swap

* [a b -- b a](std-swap)

#### time

* [String -- TimeSeriesExpr](math-time)

#### time-span

* [s:String e:String -- TimeSeriesExpr](math-time‐span)

#### topk
* [TimeSeriesExpr String Integer -- TimeSeriesExpr](topk)

#### trend

* [TimeSeriesExpr window:Duration -- TimeSeriesExpr](stateful-trend)

#### true

* [ -- Query](query-true)

#### tuck

* [? -- ?](std-tuck)

#### vspan

* [? -- ?](style-vspan)

     