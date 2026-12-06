# Criterion bench results — 75bc198

    host=mac-server
    os=Linux 6.8.0-149-generic x86_64
    cpu=Intel(R) Xeon(R) W-3245 CPU @ 3.20GHz
    cores=32
    rustc=rustc 1.95.0 (59807616e 2026-04-14)
    cargo=cargo 1.95.0 (f2d3ce0bd 2026-03-21)
    git_sha=75bc198
    git_ref=refs/heads/main
    ts=2026-12-06T15:16:06Z

## Throughput (rows/sec)

| Size | Mean | Std Dev | Throughput |
|------|------|---------|------------|
| 1000 | 492736 ns | 102425 ns | 2029483 rows/sec |
| 10000 | 4338536 ns | 529298 ns | 2304925 rows/sec |
| 100000 | 44221926 ns | 3320461 ns | 2261322 rows/sec |
