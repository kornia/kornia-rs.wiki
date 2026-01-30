![Google Summer of Code](https://raw.githubusercontent.com/kornia/data/main/gsoc_2024_banner.png)

⚠️ ⚠️ [[ **READ APPLICATION PROTOCOL**]](https://github.com/kornia/kornia-rs/wiki/Google-Sumer-of-Code-Application) ⚠️ ⚠️

# Kornia-rs GSoC 2026 Project Ideas

**Timeline (official):**
- Org application deadline: **Feb 3, 2026 (18:00 UTC)**
- Accepted orgs announced: **Feb 19, 2026 (18:00 UTC)**
- Contributor application window: **Mar 16–Mar 31, 2026 (18:00 UTC)**

**How this ideas list helps our application:**
- Clear, scoped projects with measurable outcomes
- Defined prerequisites and evaluation criteria
- Community impact across core kornia-rs crates

## AI Tooling Policy (GSoC 2026)

We follow Google’s 2026 guidance on AI tooling for both contributors and mentoring orgs. **Using AI is allowed only when it is transparent, limited, and fully understood by the contributor.** Raw AI output is not accepted.

**Allowed uses (with disclosure):**
- Research and learning (reading papers, summarizing docs)
- Boilerplate/refactoring, test scaffolding, or debugging support

**Not allowed:**
- Submitting AI‑generated proposals as-is
- Committing code you cannot fully explain
- Copying AI output without review and verification

**Contributor responsibility:** You remain 100% responsible for correctness, licensing, and explaining every line you submit. If you used AI, say where and how in your proposal and PRs.

---

## Projects Index

1. [CUDA acceleration for kornia-tensor and kornia-imgproc](#cuda-acceleration-for-kornia-tensor-and-kornia-imgproc)
2. [Expand kornia-vlm with ONNX/TensorRT backends](#expand-kornia-vlm-with-onnxtensorrt-backends)
3. [kornia-SLAM: baseline Visual-Inertial Odometry (VIO)](#kornia-slam-baseline-visual-inertial-odometry-vio)
4. [Bubbaloop robotics learning framework: navigation + manipulation demos](#bubbaloop-robotics-learning-framework-navigation--manipulation-demos)

**Projects are ordered by soft priority.**

---

## 1. CUDA acceleration for kornia-tensor and kornia-imgproc

**Description**
Implement GPU kernels for core tensor ops and image processing transforms in Rust. Focus on frequently used operations (resize, warp_affine/warp_perspective, color transforms, distance transform) and ensure API parity with existing CPU implementations. Use CubeCL (multi-platform GPU compute in Rust) and/or native CUDA interop as appropriate.

**Expected Outcomes**
- Minimal CUDA backend for kornia-tensor ops used by kornia-imgproc
- GPU implementations for a handful of high-impact transforms
- Benchmarks vs CPU and basic docs/examples

**Resources**
- CubeCL (Rust GPU compute): https://github.com/tracel-ai/cubecl
- CUDA Toolkit docs: https://docs.nvidia.com/cuda/
- kornia-rs repository: https://github.com/kornia/kornia-rs

**Possible Mentors**: TBA
**Difficulty**: Hard
**Duration**: 350 hours

---

## 2. Expand kornia-vlm with ONNX/TensorRT backends

**Description**
Bring more vision-language models from kornia (PyTorch) into kornia-rs and deliver optimized inference via ONNX Runtime with TensorRT where available. Focus on model portability and clear runtime selection (CPU/CUDA/TensorRT), with an emphasis on embedded targets (e.g., Jetson).

**Expected Outcomes**
- 1–2 VLM models integrated into kornia-vlm
- ONNX Runtime backend + optional TensorRT path
- Benchmarks and a small demo

**Resources**
- ONNX Runtime TensorRT Execution Provider: https://onnxruntime.ai/docs/execution-providers/TensorRT-ExecutionProvider.html
- ONNX-TensorRT backend: https://github.com/onnx/onnx-tensorrt
- Kornia (PyTorch) project: https://github.com/kornia/kornia
- kornia-rs repository: https://github.com/kornia/kornia-rs

**Possible Mentors**: TBA
**Difficulty**: Medium–Hard
**Duration**: 350 hours

---

## 3. kornia-SLAM: baseline Visual-Inertial Odometry (VIO)

**Description**
Formalize the kornia-SLAM crate into kornia-rs and implement a baseline visual-inertial odometry pipeline. Start with an RGB-D or stereo + IMU path (depending on data availability), then adapt to a minimal monocular + IMU baseline. Emphasis on a modular API that can later host learning-based modules.

**Expected Outcomes**
- kornia-slam crate integrated into workspace
- Baseline VIO pipeline + dataset evaluation
- Documentation + example CLI

**Resources**


**Possible Mentors**: TBA
**Difficulty**: Hard
**Duration**: 350 hours

---

## 4. Bubbaloop robotics learning framework: navigation + manipulation demos

**Description**
Build a foundational robotics learning framework in Rust with two concrete end-to-end examples:
1) A mobile rover navigation pipeline (A→B)
2) A manipulation pipeline (e.g., coffee preparation)
Focus on clear interfaces, simulation or hardware-optional tooling, and reusable training/evaluation scripts.

**Expected Outcomes**
- Base Bubbaloop framework with modular pipelines
- Navigation + manipulation demos
- Documentation + demo video

**Resources**
- Kornia ecosystem (Bubbaloop listed): https://kornia.github.io/
- kornia-rs repository: https://github.com/kornia/kornia-rs

**Possible Mentors**: TBA
**Difficulty**: Medium–Hard
**Duration**: 350 hours

---

## General Evaluation Criteria

- Code quality: idiomatic Rust, clear APIs, tests, docs
- Performance: benchmarks and regression tracking where relevant
- Reproducibility: scripts, datasets, and/or instructions to validate results
- Impact: usefulness to kornia-rs users and downstream projects

## Prerequisites (Required for Consideration)

To reduce spam proposals and prioritize contributors who can execute, applicants must complete **all** of the following before submitting a final proposal:

- Join our community chat and introduce yourself
- Make at least **one small, accepted PR** to kornia-rs (or related crate)
- Share a draft proposal with a mentor for feedback
- Be able to explain the code you submitted (short interview or async review)

## Selection Process (How we evaluate)

We **select contributors, not proposals**. Proposals help shortlist, but we prioritize:
- Engagement in the community and responsiveness to feedback
- Demonstrated ability to explain code and design choices
- Evidence of learning and independent problem‑solving

## Pre-Application Work (Recommended)

- Read the application protocol and join the community channels
- Pick a project and submit a small PR to kornia-rs
- Write a short design proposal with milestones and risks
