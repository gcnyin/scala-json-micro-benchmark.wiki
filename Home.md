Welcome to the scala-json-micro-benchmark wiki!

Result:

```
[info] Benchmark                                    Mode  Cnt        Score   Error  Units
[info] JsonParseTest.circeParse                    thrpt    2   923259.397          ops/s
[info] JsonParseTest.jacksonParse                  thrpt    2  1296176.255          ops/s
[info] JsonParseTest.upickleParse                  thrpt    2  1222041.917          ops/s
[info] JsonSerializationTest.circeSerialization    thrpt    2   758895.103          ops/s
[info] JsonSerializationTest.jacksonSerialization  thrpt    2  2021829.394          ops/s
[info] JsonSerializationTest.upickleSerialization  thrpt    2  1118938.395          ops/s
[success] Total time: 256 s (04:16), completed Dec 24, 2021, 9:42:43 PM
```