# Criterion bench results — 75bc198

    host=mac-server
    os=Linux 6.8.0-149-generic x86_64
    cpu=Intel(R) Xeon(R) W-3245 CPU @ 3.20GHz
    cores=32
    rustc=rustc 1.95.0 (59807616e 2026-04-14)
    cargo=cargo 1.95.0 (f2d3ce0bd 2026-03-21)
    git_sha=75bc198
    git_ref=refs/heads/main
    ts=2026-12-20T06:05:39Z

## Throughput (rows/sec)

| Size | Mean | Std Dev | Throughput |
|------|------|---------|------------|
| 1000 | 250771 ns | 84462 ns | 3987710 rows/sec |
| 10000 | 2551532 ns | 581239 ns | 3919214 rows/sec |
| 100000 | 23046997 ns | 3445595 ns | 4338960 rows/sec |
