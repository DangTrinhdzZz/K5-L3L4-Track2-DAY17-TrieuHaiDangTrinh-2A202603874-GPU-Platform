# Parcel image classification at 100x scale

## 1. Application and load

Sorting-station cameras send 64x64 parcel crops. The path is ingress → CPU decode/normalise → bounded queue → GPU ResNet-18 inference → class result. I use a planning assumption of 20 peak requests/s, a 3x peak-to-average ratio, and a 250 ms p95 SLO.

## 2. Bottleneck

The measured selected GPU pipeline sustained 1112.9 images/s with 7.97 ms p95 batch latency. The frozen profile measured 11.1 ms data wait and 41.6 ms move+compute. In S2, W1 processes achieved 2.38x at eight workers while W3 async achieved 7.74x; this indicates Python CPU work and IO waiting need different concurrency strategies.

## 3. Sizing

For the CPU tier, one replica at 40 rps and 70% target utilization provides 28 effective rps, so `ceil(20/28)=1`. For the GPU tier, one measured replica provides far more than the assumed 20 rps, so `ceil(20/(1112.9*0.7))=1`. Little's Law gives CPU `L=20*0.01=0.2` and GPU `L=20*0.00797373=0.1595` in-flight requests. Cold-start headroom is `20*0.194832=3.90` request-equivalents.

## 4. Architecture and scaling

The CPU preprocessor is a Deployment scaled by queue depth and CPU. The classifier is an InferenceService with a dedicated GPU per replica, readiness gated on model load, and queue-depth scaling. Queue depth is preferred over CPU alone because the S2 simulation measured 5 s p95 wait for queue policy versus 109 s for CPU policy under the same seed and genuine S1 cold start.

## 5. GPU strategy

The primary tier uses one dedicated GPU per replica to keep latency predictable. A production cluster would use a device plugin and node labels; time-slicing can reduce cost for low-volume stations but weakens latency isolation. Kueue or an equivalent quota system should protect GPU capacity between teams.

## 6. Manifests

`manifests/classifier.yaml` defines the GPU Deployment and Service. `manifests/preprocessor.yaml` defines the CPU Deployment. `manifests/scaler.yaml` defines a queue-oriented ScaledObject. Images and queue metric adapters are explicit external prerequisites; these manifests were validated as YAML but not deployed.

## 7. Failure modes

The design covers GPU OOM, queue bursts, slow model readiness, and uneven shard load. Detection uses GPU memory, queue p95, readiness, and per-worker imbalance metrics; responses are bounded admission, queue-aware scaling, readiness gating, and rebalancing.

## 8. Cost and alternative

The cost is an illustrative assumption of $0.35/GPU-hour, clearly not a provider quote. One always-on GPU is 24 GPU-hours/day. At 20 rps continuously, 1,728,000 requests/day gives approximately $0.00486 per 1,000 requests. A cheaper alternative is CPU-only inference during average load and one GPU only for bursts; its trade-off is higher latency and weaker SLO headroom. No paid deployment was performed.

AI assistance was used for implementation, experiments, analysis, and documentation under the student-reported authorization; no deployment or cloud billing is claimed.
