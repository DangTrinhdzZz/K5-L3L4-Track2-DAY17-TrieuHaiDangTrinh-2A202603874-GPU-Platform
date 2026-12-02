# AI20K Day17 — GPU Platform

## 1. Thông tin

- Họ tên: Trieu Hai Dang Trinh
- MSSV: 2A202603874
- Lab: K5-L3L4-Track2-DAY17

## 2. Môi trường thực tế

Windows 11, Python 3.12.10 trong `.venv`, AMD Ryzen laptop CPU, 8 logical workers, NVIDIA GeForce RTX 3050 Laptop GPU 6 GB, driver 591.66, PyTorch 2.9.1+cu128, CUDA runtime 12.8, torchvision 0.24.1+cu128, cuDNN 91002, capability 8.6. `torch.cuda.is_available()` và CUDA matmul synchronization đều PASS. Chi tiết: [STACK](../../submission/s1/STACK.md), [env.json](../../results/env.json), [local.json](../../results/local.json).

## 3. CP1

Dataset `data/cifar10k.npz` có 10,000 ảnh train và 2,000 ảnh test. Spawn probe, IO server và regression tests đều PASS. MSSV declaration nằm ở [student.txt](../../submission/student.txt).

## 4. CP2 — GPU

Baseline: 433 train img/s, 967 inference img/s, p95 12.38 ms, cold start 0.2 s, agreement 1.000. Frozen FP32 profile: data wait 11.1 ms và move+compute 41.6 ms.

| Tag | Train img/s | Infer img/s | p95 | Agreement | Kết luận |
|---|---:|---:|---:|---:|---|
| baseline | 433 | 967 | 12.38 ms | 1.000 | reference |
| workers2 | 382 | 126 | 34.77 ms | 1.000 | negative |
| pinned_transfer | 497 | 1113 | 7.97 ms | 1.000 | selected |
| amp_infer | 515 | 1081 | 9.13 ms | 1.000 | valid, not selected |

The selected configuration uses pinned host memory and non-blocking copies. The two changes are a single coupled transfer mechanism. Workers=2 was worse on Windows because startup and prefetch overhead dominated.

## 5. CP3 — execution matrix

Predictions were committed before measurement in commit `aee126b`, and are explicitly AI-assisted. With 8 workers, measured speedups were: W1 sequential/threads/processes/async = 1.00/0.76/2.38/0.74; W2 = 1.00/7.69/3.03/1.00; W3 = 1.00/6.89/4.32/7.74. W1 processes suit GIL-bound Python, W2 threads benefit from native hashlib code, and W3 async best overlaps socket waits.

W1 process times for n=1,2,4,8 were 2.875, 1.884, 1.557, and 3.139 s. The n=8 regression shows contention and startup overhead; this is not ideal linear scaling. Evidence: [matrix](../../results/s2/matrix.json), [scale](../../results/s2/scale_w1_processes.json), [predictions](../../submission/s2/predictions.yaml).

## 6. CP4 — sharding and autoscaling

Sharding processed 6,000 parcels exactly once, with zero missing, zero duplicates, and 1.03× imbalance. Full parcel IDs are hashed with SHA-256 to avoid Python hash randomization and depot hot spots.

Using seed 123 and genuine S1 cold start 0.1948 s, queue policy produced p95 wait 5 s, 220 worker-seconds, cost 402.2. CPU policy produced p95 wait 109 s, 193 worker-seconds, cost 16,127.2. Queue scaling costs more workers but avoids the cost function’s heavy late-task penalty.

## 7. CP5 — design

The design is a parcel-camera classifier with CPU preprocessing and a dedicated-GPU classifier tier. At an assumed peak 20 rps, one CPU replica and one GPU replica satisfy the sizing formula. Little’s Law gives 0.2 CPU and 0.1595 GPU in-flight requests. See [DESIGN.md](../../submission/s3/DESIGN.md), [design.yaml](../../submission/s3/design.yaml), and the three manifests. These manifests were YAML-validated but not deployed.

## 8. Problems and limitations

The first matrix attempt contended with a simultaneously running scale command and failed W3 connections; rerunning the matrix alone produced all 12 cells. Windows console encoding required `PYTHONIOENCODING=utf-8`; no frozen source was modified. GPU thresholds remain provisional per the rubric. No paid cloud deployment, YOLOX, TensorRT, Ray, or Gloo bonus experiment is claimed.

## 9. AI disclosure

Codex assisted with permitted implementation, pre-experiment predictions, measurement execution, numerical analysis, design, documentation, testing, and Git delivery under the student-reported updated AI authorization. Measurements are genuine outputs of the repository tools; assumptions and illustrative pricing are labeled. The student remains responsible for reviewing the artifacts and submitting the repository URL through the LMS.
