# Criterion bench results — 75bc198

    host=mac-server
    os=Linux 6.8.0-149-generic x86_64
    cpu=Intel(R) Xeon(R) W-3245 CPU @ 3.20GHz
    cores=32
    rustc=rustc 1.95.0 (59807616e 2026-04-14)
    cargo=cargo 1.95.0 (f2d3ce0bd 2026-03-21)
    git_sha=75bc198
    git_ref=refs/heads/main
    ts=2026-12-13T20:43:28Z

## Throughput (rows/sec)

| Size | Mean | Std Dev | Throughput |
|------|------|---------|------------|
| 1000 | 217237 ns | 51989 ns | 4603278 rows/sec |
| 10000 | 2156864 ns | 620447 ns | 4636361 rows/sec |
| 100000 | 27073589 ns | 7779121 ns | 3693637 rows/sec |
