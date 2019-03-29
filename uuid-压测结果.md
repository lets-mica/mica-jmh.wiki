## 压测结果
| Benchmark                  |  Mode  |  Cnt |       Score  |   Error  |  Units | 
| -------------------------  | ------ | ---- | ------------ | -------- | ------ |
| jdk8UUId                   | thrpt  |  5   |   496.553 ±  |   70.790 | ops/ms |
| jdk8ThreadLocalRandomUUId  | thrpt  |  5   |  1136.980 ±  |   27.014 | ops/ms |
| hutoolSimpleUUID           | thrpt  |  5   |  1675.256 ±  |  267.834 | ops/ms |
| micaUUId（java9 方式）       | thrpt  |  5   | 14508.785 ±  | 4052.360 | ops/ms |
