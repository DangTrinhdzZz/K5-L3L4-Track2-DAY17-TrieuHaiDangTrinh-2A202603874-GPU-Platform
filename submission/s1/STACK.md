# S1 stack and provenance

The measurements were executed with `.venv\Scripts\python.exe` on Windows 11.

- CPU: AMD Ryzen 5 7235HS-class laptop CPU, 8 logical workers reported by the lab.
- GPU: NVIDIA GeForce RTX 3050 Laptop GPU, 6,144 MiB VRAM, compute capability 8.6.
- Driver: 591.66.
- PyTorch: 2.9.1+cu128; bundled CUDA runtime 12.8; torchvision 0.24.1+cu128; cuDNN 91002.
- `torch.cuda.is_available()` was true and a CUDA matmul synchronized successfully on `cuda:0`.

The NVIDIA driver is the host component that exposes the GPU interface. PyTorch's wheel supplies the CUDA runtime libraries used by the process; this is distinct from installing a system CUDA Toolkit. cuDNN supplies optimized neural-network kernels. The reported capability is 8.6 (Ampere), not sm_90; therefore sm_90-specific claims would not apply to this GPU.

S1 requires a real accelerator because its throughput and device-validity guards measure CUDA execution. S2 is primarily CPU/process/IO experimentation and therefore runs independently of the GPU.

The benchmark and profile artifacts record the exact fingerprint and pipeline SHA. Temporary checkpoint weights and profiler traces were not committed.
