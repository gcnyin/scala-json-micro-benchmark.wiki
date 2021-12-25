Note! `upickleMessagePack` is not json, for reference only 

```
[info] Benchmark                              Mode  Cnt        Score        Error  Units
[info] JsonParse.circe                       thrpt    3   670445.202 ±  16349.853  ops/s
[info] JsonParse.jackson                     thrpt    3   856665.619 ± 126683.879  ops/s
[info] JsonParse.json4sNative                thrpt    3   182164.779 ±  57127.238  ops/s
[info] JsonParse.playJson                    thrpt    3   387970.963 ±  51524.286  ops/s
[info] JsonParse.sprayJson                   thrpt    3   539052.625 ± 114907.878  ops/s
[info] JsonParse.upickleJson                 thrpt    3   860397.603 ±  94631.147  ops/s
[info] JsonParse.upickleMessagePack          thrpt    3  1553688.581 ± 360503.798  ops/s
[info] JsonSerialization.circe               thrpt    3   593399.297 ± 239142.468  ops/s
[info] JsonSerialization.jackson             thrpt    3  1533224.650 ± 535683.583  ops/s
[info] JsonSerialization.json4sNative        thrpt    3   261794.604 ±  99952.758  ops/s
[info] JsonSerialization.playJson            thrpt    3   215091.030 ±  56102.669  ops/s
[info] JsonSerialization.sprayJson           thrpt    3   792892.480 ±  16235.692  ops/s
[info] JsonSerialization.upickleJson         thrpt    3   909801.724 ± 170698.759  ops/s
[info] JsonSerialization.upickleMessagePack  thrpt    3  2142913.935 ± 468423.589  ops/s
```