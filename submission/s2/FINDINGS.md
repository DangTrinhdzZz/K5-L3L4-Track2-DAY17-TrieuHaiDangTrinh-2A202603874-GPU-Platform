# S2 findings

## Predictions versus measurements

The committed pre-measurement predictions are in `submission/s2/predictions.yaml` (commit `aee126b`). W1 was predicted to favor processes; W2 threads; W3 async. The measured matrix confirmed the qualitative model: W1 processes reached 2.38x, W2 threads 7.69x, and W3 async 7.74x. The exact measured values are in `results/s2/matrix.json`. W1 async was slower because async does not parallelize CPU-bound Python; W3 processes incurred more overhead than async for this IO workload.

## Amdahl analysis

The W1 process times for n=1,2,4,8 were 2.875, 1.884, 1.557, and 3.139 seconds. The n=4 point is the best observed point; n=8 regressed due to process and CPU contention. Fitting `S(n)=1/(s+(1-s)/n)` to the observed speedups gives a noisy effective serial/overhead fraction, so the curve is interpreted as a measurement of contention as well as parallelism rather than ideal scaling.

## Sharding and autoscaling

The shard run processed 6,000 parcels exactly once, with zero missing, zero duplicates, and 1.03x imbalance. Stable SHA-256 hashing of the full parcel identity avoids Python's per-process hash randomization and depot hot spots.

With genuine S1 cold start 0.1948 s, seed 123, queue policy p95 wait was 5 s, worker-seconds 220, and cost 402.2. CPU policy p95 wait was 109 s, worker-seconds 193, and cost 16,127.2. Queue policy spends more worker-seconds but reduces queue delay dramatically; the cost function heavily penalizes late-task seconds.
