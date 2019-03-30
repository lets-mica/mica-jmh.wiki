## 压测结果
```text
Benchmark                      Mode  Cnt     Score    Error   Units
DateBenchmark.java8DateUtil   thrpt    5  2405.924 ± 44.912  ops/ms
DateBenchmark.micaDateUtil    thrpt    5  2541.753 ± 48.321  ops/ms
DateBenchmark.hutoolDateUtil  thrpt    5  2775.531 ± 13.526  ops/ms
```

## 结论
hutool 使用的 common lang3 的 FastDateFormat 占用优势。