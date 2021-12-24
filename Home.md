Welcome to the scala-json-micro-benchmark wiki!

Result:

```
[info] Benchmark                                    Mode  Cnt        Score        Error  Units
[info] JsonParseTest.circeParse                    thrpt    3   951184.117 ± 279182.005  ops/s
[info] JsonParseTest.jacksonParse                  thrpt    3  1303145.479 ± 113579.062  ops/s
[info] JsonParseTest.json4sParse                   thrpt    3   265172.810 ±  26597.300  ops/s
[info] JsonParseTest.upickleParse                  thrpt    3  1200556.675 ± 244352.179  ops/s
[info] JsonSerializationTest.circeSerialization    thrpt    3   812814.481 ± 179872.989  ops/s
[info] JsonSerializationTest.jacksonSerialization  thrpt    3  2112752.730 ± 830320.703  ops/s
[info] JsonSerializationTest.json4sSerialization   thrpt    3   314266.130 ± 268960.176  ops/s
[info] JsonSerializationTest.upickleSerialization  thrpt    3  1182589.888 ± 308851.096  ops/s
```