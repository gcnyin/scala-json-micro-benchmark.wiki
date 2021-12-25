```
[info] Benchmark                        Mode  Cnt        Score        Error  Units
[info] JsonParse.circe                 thrpt    3   908566.755 ±  78510.954  ops/s
[info] JsonParse.jackson               thrpt    3  1287758.379 ±  56168.433  ops/s
[info] JsonParse.json4sNative          thrpt    3   248634.994 ± 250225.948  ops/s
[info] JsonParse.playJson              thrpt    3   545291.797 ±  68849.270  ops/s
[info] JsonParse.upickle               thrpt    3  1310474.055 ± 564473.436  ops/s
[info] JsonSerialization.circe         thrpt    3   781748.933 ± 426881.546  ops/s
[info] JsonSerialization.jackson       thrpt    3  2040160.566 ± 469267.530  ops/s
[info] JsonSerialization.json4sNative  thrpt    3   290518.884 ±  53959.640  ops/s
[info] JsonSerialization.playJson      thrpt    3   270793.605 ± 103023.791  ops/s
[info] JsonSerialization.upickle       thrpt    3  1135084.863 ± 396543.896  ops/s
```