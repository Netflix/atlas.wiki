
Reference for operations available in the stack language. Use the sidebar to navigate.

List(### -rot

* [* a b -- b * a](‐rot)
, ### 2over

* [? -- ?](2over)
, ### abs

* [TimeSeriesExpr -- TimeSeriesExpr](abs)
, ### add

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](add)
, ### all

* [Query -- DataExpr](all)
, ### alpha

* [TimeSeriesExpr String -- StyleExpr](alpha)
, ### and

* [Query Query -- Query](and)
* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](and)
, ### area

* [? -- ?](area)
, ### avg

* [? -- ?](avg)
, ### axis

* [TimeSeriesExpr String -- StyleExpr](axis)
, ### by

* [af:AggregateFunction keys:List -- DataExpr](by)
* [TimeSeriesExpr keys:List -- TimeSeriesExpr](by)
, ### call

* [? List -- ?](call)
, ### cf-avg

* [AggregateFunction -- DataExpr](cf‐avg)
, ### cf-max

* [AggregateFunction -- DataExpr](cf‐max)
, ### cf-min

* [AggregateFunction -- DataExpr](cf‐min)
, ### cf-sum

* [AggregateFunction -- DataExpr](cf‐sum)
, ### clear

* [* -- <empty>](clear)
, ### color

* [TimeSeriesExpr String -- StyleExpr](color)
, ### const

* [Double -- TimeSeriesExpr](const)
, ### count

* [Query -- DataExpr](count)
* [TimeSeriesExpr -- TimeSeriesExpr](count)
, ### cq

* [Expr Query -- Expr](cq)
, ### depth

* [ -- N](depth)
, ### derivative

* [TimeSeriesExpr -- TimeSeriesExpr](derivative)
, ### des

* [TimeSeriesExpr training:Int alpha:Double beta:Double -- TimeSeriesExpr](des)
, ### des-epic-signal

* [? -- ?](des‐epic‐signal)
, ### des-epic-viz

* [? -- ?](des‐epic‐viz)
, ### des-fast

* [? -- ?](des‐fast)
, ### des-simple

* [? -- ?](des‐simple)
, ### des-slow

* [? -- ?](des‐slow)
, ### des-slower

* [? -- ?](des‐slower)
, ### dist-avg

* [? -- ?](dist‐avg)
, ### dist-max

* [? -- ?](dist‐max)
, ### dist-stddev

* [? -- ?](dist‐stddev)
, ### div

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](div)
, ### drop

* [a -- ](drop)
, ### dup

* [a -- a a](dup)
, ### each

* [items:List f:List -- f(items[0]) ... f(items[N])](each)
, ### eq

* [k:String v:String -- Query](eq)
, ### fadd

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](fadd)
, ### false

* [ -- Query](false)
, ### fcall

* [? -- ?](fcall)
, ### fdiv

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](fdiv)
, ### filter

* [TimeSeriesExpr TimeSeriesExpr -- FilterExpr](filter)
, ### fmul

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](fmul)
, ### format

* [pattern:String args:List -- str:String](format)
, ### fsub

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](fsub)
, ### ge

* [k:String v:String -- Query](ge)
* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](ge)
, ### get

* [k -- vars[k]](get)
, ### gt

* [k:String v:String -- Query](gt)
* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](gt)
, ### has

* [k:String -- Query](has)
, ### head

* [DataExpr Int -- DataExpr](head)
, ### in

* [k:String vs:List -- Query](in)
, ### integral

* [TimeSeriesExpr -- TimeSeriesExpr](integral)
, ### le

* [k:String v:String -- Query](le)
* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](le)
, ### legend

* [TimeSeriesExpr String -- StyleExpr](legend)
, ### line

* [? -- ?](line)
, ### list

* [* -- List(*)](list)
, ### ls

* [TimeSeriesExpr String -- StyleExpr](ls)
, ### lt

* [k:String v:String -- Query](lt)
* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](lt)
, ### lw

* [TimeSeriesExpr String -- StyleExpr](lw)
, ### map

* [items:List f:List -- List(f(items[0]) ... f(items[N]))](map)
, ### max

* [Query -- DataExpr](max)
* [TimeSeriesExpr -- TimeSeriesExpr](max)
, ### min

* [Query -- DataExpr](min)
* [TimeSeriesExpr -- TimeSeriesExpr](min)
, ### mul

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](mul)
, ### ndrop

* [aN ... a0 N -- aN](ndrop)
, ### neg

* [TimeSeriesExpr -- TimeSeriesExpr](neg)
, ### nip

* [? -- ?](nip)
, ### nlist

* [aN ... a0 N -- aN List(aN-1 ... a0)](nlist)
, ### not

* [Query -- Query](not)
, ### offset

* [TimeSeriesExpr Duration -- TimeSeriesExpr](offset)
* [TimeSeriesExpr List -- StyleExpr](offset)
, ### or

* [Query Query -- Query](or)
* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](or)
, ### over

* [a b -- a b a](over)
, ### pct

* [? -- ?](pct)
, ### per-step

* [TimeSeriesExpr -- TimeSeriesExpr](per‐step)
, ### pick

* [aN ... a0 N -- aN ... a0 aN](pick)
, ### random

* [ -- TimeSeriesExpr](random)
, ### re

* [k:String v:String -- Query](re)
, ### reic

* [k:String v:String -- Query](reic)
, ### roll

* [aN ... a0 N -- aN-1 ... a0 aN](roll)
, ### rolling-count

* [TimeSeriesExpr n:Int -- TimeSeriesExpr](rolling‐count)
, ### rot

* [a ... b -- ... b a](rot)
, ### set

* [k v -- ](set)
, ### sqrt

* [TimeSeriesExpr -- TimeSeriesExpr](sqrt)
, ### sset

* [? -- ?](sset)
, ### stack

* [? -- ?](stack)
, ### stat

* [TimeSeriesExpr String -- FilterExpr](stat)
, ### stat-avg

* [ -- FilterExpr](stat‐avg)
, ### stat-avg-mf

* [? -- ?](stat‐avg‐mf)
, ### stat-max

* [ -- FilterExpr](stat‐max)
, ### stat-max-mf

* [? -- ?](stat‐max‐mf)
, ### stat-min

* [ -- FilterExpr](stat‐min)
, ### stat-min-mf

* [? -- ?](stat‐min‐mf)
, ### stat-total

* [ -- FilterExpr](stat‐total)
, ### sub

* [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr](sub)
, ### sum

* [Query -- DataExpr](sum)
* [TimeSeriesExpr -- TimeSeriesExpr](sum)
, ### swap

* [a b -- b a](swap)
, ### time

* [String -- TimeSeriesExpr](time)
, ### trend

* [TimeSeriesExpr window:Duration -- TimeSeriesExpr](trend)
, ### true

* [ -- Query](true)
, ### tuck

* [? -- ?](tuck)
, ### vspan

* [? -- ?](vspan)
)
