## 压测环境

* OS: macOS Mojave
* CPU: 2.8 GHz Intel Core i5
* RAM: 8 GB 1600 MHz DDR3
* JVM: Oracle 1.8.0_201 64 bits

## 压测结果
| Benchmark                  |  Mode  |  Cnt |       Score  |   Error  |  Units | 
| -------------------------  | ------ | ---- | ------------ | -------- | ------ |
| jdk8UUId                   | thrpt  |  5   |   496.553 ±  |   70.790 | ops/ms |
| jdk8ThreadLocalRandomUUId  | thrpt  |  5   |  1136.980 ±  |   27.014 | ops/ms |
| hutoolSimpleUUID           | thrpt  |  5   |  1675.256 ±  |  267.834 | ops/ms |
| micaUUId（java9 方式）       | thrpt  |  5   | 15016.316 ±  | 3018.327 | ops/ms |
