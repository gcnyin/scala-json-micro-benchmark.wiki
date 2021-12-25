Note! `upickleMessagePack` is not json, for reference only 

```
[info] Benchmark                              Mode  Cnt        Score        Error  Units
[info] JsonParse.circe                       thrpt    3   941292.292 ± 364283.651  ops/s
[info] JsonParse.jackson                     thrpt    3  1266873.401 ± 230638.698  ops/s
[info] JsonParse.json4sNative                thrpt    3   256100.400 ±  76721.388  ops/s
[info] JsonParse.playJson                    thrpt    3   552141.335 ± 133859.349  ops/s
[info] JsonParse.upickleJson                 thrpt    3  1283320.377 ± 280055.523  ops/s
[info] JsonParse.upickleMessagePack          thrpt    3  2231936.045 ± 669370.713  ops/s
[info] JsonSerialization.circe               thrpt    3   781262.986 ± 193903.475  ops/s
[info] JsonSerialization.jackson             thrpt    3  2031095.672 ± 553126.500  ops/s
[info] JsonSerialization.json4sNative        thrpt    3   318091.170 ±  96140.327  ops/s
[info] JsonSerialization.playJson            thrpt    3   269584.843 ±  81529.233  ops/s
[info] JsonSerialization.upickleJson         thrpt    3  1279346.109 ± 380592.333  ops/s
[info] JsonSerialization.upickleMessagePack  thrpt    3  2661210.647 ± 577931.189  ops/s
```