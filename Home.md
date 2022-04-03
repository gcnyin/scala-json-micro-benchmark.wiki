Benchmarked on [TencentCloud Lighthouse](https://cloud.tencent.com/product/lighthouse) 2c4g.

Note!

- `upickleMessagePack` is not json, for reference only.
- `upickleJson`'s json format is not compatible with others

JsonParse

```
[info] Benchmark                              Mode  Cnt        Score        Error  Units
[info] JsonParse.circe                       thrpt    3   505740.128 ?  11964.325  ops/s
[info] JsonParse.jackson                     thrpt    3   633178.076 ?  47610.356  ops/s
[info] JsonParse.json4sNative                thrpt    3   142987.030 ?  13503.367  ops/s
[info] JsonParse.jsoniter                    thrpt    3  1881635.529 ?  87872.432  ops/s
[info] JsonParse.playJson                    thrpt    3   318200.237 ?  10092.656  ops/s
[info] JsonParse.sprayJson                   thrpt    3   395100.767 ?   9918.018  ops/s
[info] JsonParse.upickleJson                 thrpt    3   723541.044 ?  24502.257  ops/s
[info] JsonParse.upickleMessagePack          thrpt    3   960217.783 ?  10680.616  ops/s
[info] JsonParse.zioJson                     thrpt    3   682309.895 ?  17430.751  ops/s
```

JsonSerialization

```
[info] Benchmark                              Mode  Cnt        Score        Error  Units
[info] JsonSerialization.circe               thrpt    3   461236.763 ?  11407.384  ops/s
[info] JsonSerialization.jackson             thrpt    3  1219029.982 ?  80299.187  ops/s
[info] JsonSerialization.json4sNative        thrpt    3   183971.466 ?   5394.122  ops/s
[info] JsonSerialization.jsoniter            thrpt    3  3299361.456 ?  55941.916  ops/s
[info] JsonSerialization.playJson            thrpt    3   155936.198 ?  18746.931  ops/s
[info] JsonSerialization.sprayJson           thrpt    3   575085.347 ?  39745.738  ops/s
[info] JsonSerialization.upickleJson         thrpt    3   710196.418 ?  15383.885  ops/s
[info] JsonSerialization.upickleMessagePack  thrpt    3  1368538.034 ? 149408.904  ops/s
[info] JsonSerialization.zioJson             thrpt    3  1003141.543 ?  15389.887  ops/s
```