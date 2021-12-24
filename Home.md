Welcome to the scala-json-micro-benchmark wiki!

Result:

```
[info] Benchmark                                Mode  Cnt        Score         Error  Units
[info] ParseTest.circeParse                    thrpt    3   964220.534 ±  553583.736  ops/s
[info] ParseTest.jacksonParse                  thrpt    3  1223378.470 ± 2599340.723  ops/s
[info] SerializationTest.circeSerialization    thrpt    3   888562.027 ±  314050.331  ops/s
[info] SerializationTest.jacksonSerialization  thrpt    3  2105409.462 ±  834971.358  ops/s
[info] SerializationTest.upickleSerialization  thrpt    3  1591844.254 ±  416838.195  ops/s
```