## 压测结果
| Benchmark                                |  Mode  |  Cnt |       Score  |   Error  |  Units | 
| ---------------------------------------  | ------ | ---- | ------------ | -------- | ------ |
| UUIDBenchmark.jdk8UUId                   | thrpt  |  5   |   496.553 ±  |   70.790 | ops/ms |
| UUIDBenchmark.jdk8ThreadLocalRandomUUId  | thrpt  |  5   |  1136.980 ±  |   27.014 | ops/ms |
| UUIDBenchmark.hutoolSimpleUUID           | thrpt  |  5   |  1675.256 ±  |  267.834 | ops/ms |
| UUIDBenchmark.micaUUId（java9 方式）       | thrpt  |  5   | 14508.785 ±  | 4052.360 | ops/ms |
