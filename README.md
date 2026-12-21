# Hi, I'm andogensi.

**Software Engineer · Computer Science Student · Japan**

Systems programming, native applications, GPU computing, and graphics engineering.

I enjoy understanding how software works beneath the abstractions and turning that understanding into practical tools. I care about performance, usability, and maintainability — not just making things work.

[![C++](https://img.shields.io/badge/C%2B%2B-Systems%20Programming-00599C?style=flat-square&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![CUDA](https://img.shields.io/badge/CUDA-GPU%20Computing-76B900?style=flat-square&logo=nvidia&logoColor=white)](https://developer.nvidia.com/cuda-zone)
[![Windows](https://img.shields.io/badge/Windows-Native%20Development-0078D4?style=flat-square)](https://learn.microsoft.com/windows/apps/)
[![Linux](https://img.shields.io/badge/Linux-Systems-333333?style=flat-square&logo=linux&logoColor=white)](https://www.kernel.org/)

## Engineering Experience

I work on contract-based software engineering projects alongside my university studies.

- **Native Windows development:** Developing desktop applications and installers with C++, Win32, DirectX and ImGui, targeting both x64 and ARM64.
- **GPU computing:** Porting computational workloads from OpenCL to CUDA, profiling bottlenecks and optimizing execution.
- **Developer experience:** Building tools that reduce repetitive work and shorten development cycles.

## Selected Engineering Projects

Most of my substantial personal development takes place in private repositories. The projects below describe that work at a high level, with selected implementations and benchmarks made public where appropriate.

### SpicaLM — Japanese Language Model

`C++17` · `CUDA` · `cuBLAS` · `OpenMP` · `CMake`

An experimental Japanese-focused language model and a custom training and inference engine, built to understand the complete language modeling pipeline rather than rely on a high-level training framework.

- Transformer-based architecture, tokenization and dataset preparation.
- CPU and GPU execution, including custom CUDA kernels and GPU-accelerated matrix operations.
- Pre-training, supervised fine-tuning, checkpointing and inference.
- Experiments in training stability, generation quality and computational efficiency.

**[SpicaLM-Portfolio](https://github.com/andogensi/SpicaLM-Portfolio)** — Selected implementations from SpicaLM, with reproducible benchmarks and correctness tests using synthetic data. The full model and training pipeline remain private.

| Optimization | Benchmark result |
| :--- | :--- |
| Blocked attention with cuBLAS | 5.996 ms → 0.785 ms (~7.6× speedup), RTX 4050 Laptop GPU, FP32, batch 8, 4 heads, sequence length 512, head dimension 128. |
| Parallel incremental BPE | 55.850 ms → 26.384 ms (~2.1× speedup), Core Ultra 7 155H, 1 vs. 4 threads. |

The portfolio also includes cross-platform memory-mapped dataset access. See the [repository](https://github.com/andogensi/SpicaLM-Portfolio) for benchmark methodology, validation and implementation details.

### Graphics & Runtime Engineering

`C++` · `DirectX 11` · `ImGui` · `Win32` · `x86-64`

Experimental graphics and runtime tooling focused on real-time rendering, modular application architecture and software internals.

- Rendering pipelines, interactive overlays and configurable user interfaces.
- Component and module systems, command handling and persistent settings.
- Native API integration, debugging and binary analysis.

### StemStudio — AI Audio Processing

`Python` · `C++` · `PyTorch`

An audio separation application that combines machine learning with native code to address computational bottlenecks.

- Machine-learning-based audio source separation.
- Integration of Python workflows with native C++ audio processing.
- Desktop application development and testing.

### CUDAMonitor — GPU Monitoring

`C++17` · `NVML` · `DirectX 11` · `ImGui` · `ImPlot`

A native Windows desktop application for observing NVIDIA GPU behavior.

- Real-time visualization of utilization, memory, temperature and power consumption.
- Historical metric charts and multi-GPU selection.
- Native desktop UI and GPU telemetry integration.

### AltairLauncher — Native Desktop Tooling

`C#` · `WPF` · `.NET`

A Windows desktop launcher project exploring application integration, configuration management and native desktop user interfaces.

## Other Ongoing Work

**Asterism OS** — An experimental Linux-based in-vehicle computing platform, exploring navigation, user interfaces and vehicle telemetry integration.

## Public Projects

Selected implementations from my private projects, along with public libraries, educational projects and utilities.

| Project | Description |
| :--- | :--- |
| [SpicaLM-Portfolio](https://github.com/andogensi/SpicaLM-Portfolio) | Selected C++17/CUDA implementations: blocked attention, memory-mapped datasets and parallel BPE, with benchmarks and tests. |
| [V10Inference](https://github.com/andogensi/V10Inference) | Educational ONNX inference engine built with C++ and custom CUDA kernels. |
| [CppLiveTuner](https://github.com/andogensi/CppLiveTuner) | Cross-platform C++17 single-header library for runtime parameter tuning. |
| [MiniPy3DR](https://github.com/andogensi/MiniPy3DR) | Lightweight educational software 3D renderer with Python and native C++ backends. |
| [TUTAttendanceAlert](https://github.com/andogensi/TUTAttendanceAlert) | Browser extension to help students avoid missing attendance registration. |
| [CPP-LOGinout](https://github.com/andogensi/CPP-LOGinout) | Lightweight C++17 library for file and console I/O. |

## Technical Expertise

### Languages

<img alt="C++, C, C#, Python, TypeScript, JavaScript" src="https://skillicons.dev/icons?theme=dark&perline=8&i=cpp,c,cs,python,ts,js" />

`x86-64 Assembly`

### Systems & Native Engineering

`Win32 API` · `WPF` · `Qt` · `CMake` · `MSVC` · `OpenMP`

### GPU Computing & Graphics

`CUDA` · `cuBLAS` · `OpenCL` · `NVML` · `DirectX 11/12` · `ImGui`

### Machine Learning & AI

`PyTorch` · `ONNX` · `Transformer Architecture`

### Software Internals & Analysis

`IDA` · `Ghidra` · `Binary Analysis` · `Debugging` · `Performance Profiling`

## 日本語

情報系の大学に在籍しながら、ソフトウェア開発の実務と個人開発に取り組んでいます。
C++を中心としたネイティブアプリケーション開発、GPUコンピューティング、グラフィックス、ソフトウェアの内部構造に関心があります。

主力の個人開発は非公開リポジトリで行っており、このプロフィールではその概要と一部の公開プロジェクトを紹介しています。技術そのものだけでなく、利用者や開発者が抱える課題を理解し、使いやすく保守しやすいソフトウェアとして解決することを大切にしています。

## GitHub Activity

<p align="center">
  <img alt="GitHub contribution summary" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=andogensi&amp;theme=github_dark" width="95%" />
</p>
<p align="center">
  <img alt="GitHub statistics" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=andogensi&amp;theme=github_dark" width="47%" />
  <img alt="Languages by commit" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=andogensi&amp;theme=github_dark" width="47%" />
</p>

<sub>Public GitHub statistics may not reflect the full scope of my private development.</sub>

<p align="right">
  <img alt="Profile views" src="https://komarev.com/ghpvc/?username=andogensi&amp;style=flat-square&amp;color=555555" />
</p>
