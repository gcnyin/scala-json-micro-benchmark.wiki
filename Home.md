Benchmarked on mac m1.

Note!

- `upickleMessagePack` is not json, for reference only.
- `upickleJson`'s json format is not compatible with others

JsonParse

```
[info] Benchmark                        Mode  Cnt        Score         Error  Units
[info] JsonParse.circe                 thrpt    3  1154818.721 ±  243507.669  ops/s
[info] JsonParse.jackson               thrpt    3  1475734.108 ±   59289.109  ops/s
[info] JsonParse.json4sNative          thrpt    3   358249.281 ±   38343.164  ops/s
[info] JsonParse.jsoniter              thrpt    3  3452465.441 ± 1515193.546  ops/s
[info] JsonParse.playJson              thrpt    3   646299.765 ±  431128.535  ops/s
[info] JsonParse.sprayJson             thrpt    3   900498.035 ±   62838.074  ops/s
[info] JsonParse.upickleJson           thrpt    3  1570314.816 ±   67422.126  ops/s
[info] JsonParse.zioJson               thrpt    3  1258763.523 ±  780533.645  ops/s
```

JsonSerialization

```
[info] Benchmark                        Mode  Cnt        Score         Error  Units
[info] JsonSerialization.circe         thrpt    3  1116947.174 ±  204092.308  ops/s
[info] JsonSerialization.jackson       thrpt    3  3085237.170 ±  171577.677  ops/s
[info] JsonSerialization.json4sNative  thrpt    3   598811.446 ±   17254.819  ops/s
[info] JsonSerialization.jsoniter      thrpt    3  5145488.377 ±  327752.021  ops/s
[info] JsonSerialization.playJson      thrpt    3   352391.826 ±   42150.336  ops/s
[info] JsonSerialization.sprayJson     thrpt    3  1518591.288 ±   40070.480  ops/s
[info] JsonSerialization.upickleJson   thrpt    3  1796415.545 ±  326673.121  ops/s
[info] JsonSerialization.zioJson       thrpt    3  2075740.861 ±  170052.507  ops/s
```