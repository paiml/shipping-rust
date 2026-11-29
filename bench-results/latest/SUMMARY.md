# Criterion bench results — 75bc198

    host=mac-server
    os=Linux 6.8.0-149-generic x86_64
    cpu=Intel(R) Xeon(R) W-3245 CPU @ 3.20GHz
    cores=32
    rustc=rustc 1.95.0 (59807616e 2026-04-14)
    cargo=cargo 1.95.0 (f2d3ce0bd 2026-03-21)
    git_sha=75bc198
    git_ref=refs/heads/main
    ts=2026-11-29T14:48:39Z

## Throughput (rows/sec)

| Size | Mean | Std Dev | Throughput |
|------|------|---------|------------|
| 1000 | 218105 ns | 14209 ns | 4584944 rows/sec |
| 10000 | 2097844 ns | 289819 ns | 4766799 rows/sec |
| 100000 | 21297956 ns | 1470915 ns | 4695286 rows/sec |
