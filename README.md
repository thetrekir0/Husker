# Husker
Husker UCI chess engine (binary releases) - Windows x64 & ESP32-S3

## Downloads

Download the latest Windows x64 static binaries from the **Releases** section of this repository or the project page:

- Website: https://huskyy.top/husker/
- Lichess Bot (ESP32-S3): https://lichess.org/@/FiveDollarMCU

## Overview

- **Protocol:** UCI (repeating time controls / `movestogo` supported)
- **Evaluation:** Custom embedded 1.98 MB NNUE (AVX2 on x86-64, 128-bit PIE SIMD on ESP32-S3), exact KPK bitbase, optional HCE fallback
- **Threads:** Lazy SMP, 1..64 threads (default 1)
- **Hash:** 1..4096 MB (default 64)
- **Distribution:** Freeware (closed-source binaries)
