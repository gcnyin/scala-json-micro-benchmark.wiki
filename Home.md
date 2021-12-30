Benchmarked on [TencentCloud Lighthouse](https://cloud.tencent.com/product/lighthouse) 2c4g.

Note!

- `upickleMessagePack` is not json, for reference only.
- `upickleJson`'s json format is not compatible with others

JsonParse

```
[info] Benchmark                              Mode  Cnt        Score        Error  Units
[info] JsonParse.upickleJson                 thrpt    3   731365.301 ±  29667.137  ops/s
[info] JsonParse.zioJson                     thrpt    3   671657.625 ±  41726.952  ops/s
[info] JsonParse.jackson                     thrpt    3   610276.029 ±  26699.177  ops/s
[info] JsonParse.circe                       thrpt    3   508686.443 ± 139888.452  ops/s
[info] JsonParse.sprayJson                   thrpt    3   445371.766 ±  39023.084  ops/s
[info] JsonParse.playJson                    thrpt    3   318110.595 ±  15219.836  ops/s
[info] JsonParse.json4sNative                thrpt    3   141660.635 ±  24913.133  ops/s
[info] JsonParse.upickleMessagePack          thrpt    3  1225742.223 ±  64472.790  ops/s
```

JsonSerialization

```
[info] Benchmark                              Mode  Cnt        Score        Error  Units
[info] JsonSerialization.jackson             thrpt    3  1217155.364 ±  44937.689  ops/s
[info] JsonSerialization.zioJson             thrpt    3   951905.806 ±  12270.225  ops/s
[info] JsonSerialization.upickleJson         thrpt    3   691326.704 ±  12495.955  ops/s
[info] JsonSerialization.sprayJson           thrpt    3   573105.703 ±  27121.275  ops/s
[info] JsonSerialization.circe               thrpt    3   472018.914 ±  26396.819  ops/s
[info] JsonSerialization.json4sNative        thrpt    3   189860.648 ±   6516.694  ops/s
[info] JsonSerialization.playJson            thrpt    3   154630.120 ±   8369.659  ops/s
[info] JsonSerialization.upickleMessagePack  thrpt    3  1593583.805 ±  16085.187  ops/s
```