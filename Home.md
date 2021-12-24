Welcome to the scala-json-micro-benchmark wiki!

Result:

```
[info] Benchmark                                    Mode  Cnt        Score        Error  Units
[info] JsonParseTest.circeParse                    thrpt    5   923668.453 ±  36512.434  ops/s
[info] JsonParseTest.jacksonParse                  thrpt    5  1286723.590 ±  50233.084  ops/s
[info] JsonParseTest.upickleParse                  thrpt    5  1304961.338 ± 166914.458  ops/s
[info] JsonSerializationTest.circeSerialization    thrpt    5   805994.793 ±  53566.557  ops/s
[info] JsonSerializationTest.jacksonSerialization  thrpt    5  2063940.878 ± 168318.278  ops/s
[info] JsonSerializationTest.json4sSerialization   thrpt    5   305196.587 ±  30687.732  ops/s
[info] JsonSerializationTest.upickleSerialization  thrpt    5  1170903.366 ±  58051.360  ops/s
```