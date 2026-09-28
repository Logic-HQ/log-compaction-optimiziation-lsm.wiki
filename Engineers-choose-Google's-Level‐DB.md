## Why RocksDB?

RocksDB (developed by Meta, based on Google's LevelDB) is the industry-standard benchmark for LSM-Tree implementations. It is written in C++ and serves as the embedded storage backbone for world-class systems like Kafka Streams, CockroachDB, TiKV, and Ceph.
Engineers choose RocksDB for a few critical reasons:

* Embedded Architecture: It runs inside the application's process memory space. There is no network overhead or IPC (Inter-Process Communication) context switching.
* Extreme Hyper-Tuning: It offers hundreds of configuration parameters, allowing engineers to manipulate everything from bloom filter bit-allocations to custom memtable implementations.
* Production Battle-Tested: It handles petabytes of production data daily at Meta, meaning its edge-case handling (like power-failure recovery and thread safety) is rock-solid.

------------------------------

## The MySQL Alternative: LSM vs. B-Tree

Yes, MySQL is a major alternative, but it uses a fundamentally different architecture under the hood.
By default, MySQL uses the InnoDB storage engine, which is built on B+Trees. Choosing between an LSM engine (like RocksDB) and a B+Tree engine (like MySQL's InnoDB) comes down to a classic systems engineering trade-off:

| Dimension | LSM-Tree Engine (e.g., RocksDB) | B+Tree Engine (e.g., MySQL / InnoDB) |
|---|---|---|
| Primary Workload | Write-Heavy (Heavy ingestion, logging, time-series data). | Read-Heavy / In-Place Updates (Traditional transactional systems). |
| Write Mechanism | Appends sequentially to memory, flushes to disk later. | Modifies data pages directly in-place via random disk I/O. |
| Read Performance | Slower. May need to check the MemTable and multiple SSTable levels to find a key. | Faster. Point lookups consistently require a fixed number of page traversals. |
| Space Efficiency | High. Data is compacted and compressed sequentially. | Lower. Pages suffer from internal fragmentation ("holes" of empty space). |
| The Core Bottleneck | Write Amplification. Background compaction continuously re-reads and re-writes old files. | Disk I/O Bottleneck. Constantly writing random pages to disk thrashes storage hardware. |

## They can cross over.

Interestingly, you can combine them. Facebook engineered MyRocks, which replaces MySQL’s default InnoDB engine with RocksDB. This allows developers to use MySQL's relational SQL interface while benefiting from RocksDB's space savings and high write throughput underneath.