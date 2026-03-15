![Google Summer of Code](https://raw.githubusercontent.com/kornia/data/main/gsoc_2026_banner.png)

⚠️ ⚠️ [[ **READ APPLICATION PROTOCOL**]](https://github.com/kornia/kornia-rs/wiki/Google-Sumer-of-Code-Application) ⚠️ ⚠️

# Kornia-rs GSoC 2026 Project Ideas

**Timeline (official):**
- Org application deadline: **Feb 3, 2026 (18:00 UTC)**
- Accepted orgs announced: **Feb 19, 2026 (18:00 UTC)**
- Contributor application window: **Mar 16–Mar 31, 2026 (18:00 UTC)**

**How this ideas list helps our application:**
- Application-first projects with tangible, demo-driven outcomes
- Defined prerequisites and evaluation criteria
- Community impact across kornia-rs and Bubbaloop

## Guidance for Proposals

Each project listed below is a **direction, not a spec**. We don't want you to implement a feature list — we want you to **propose a demo application** built on Bubbaloop and kornia-rs.

**Work backwards:**
1. What application do you want to build?
2. What's missing in Bubbaloop/kornia-rs to make it work?
3. How will you fill those gaps and ship the demo?

**Your final deliverable has two parts:**
1. **Contributions to kornia-rs and/or Bubbaloop** — new crate functionality, APIs, integrations, or improvements that land upstream and benefit the community
2. **A working demo application** — with instructions to reproduce and a video showing it running

If the application doesn't work at the end of the project, the project has not succeeded.

See [General Evaluation Criteria](#general-evaluation-criteria) for how we assess your work.

---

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

1. [GPU-accelerated camera application on Bubbaloop](#1-gpu-accelerated-camera-application-on-bubbaloop)
2. [Local vision-language model application on Bubbaloop](#2-local-vision-language-model-application-on-bubbaloop)
3. [kornia-slam: robust visual-inertial SLAM](#3-kornia-slam-robust-visual-inertial-slam)
4. [Simulated robot application on Bubbaloop (MuJoCo)](#4-simulated-robot-application-on-bubbaloop-mujoco)
5. [Bubbaloop application for robotics or IoT](#5-bubbaloop-application-for-robotics-or-iot)

**Projects are ordered by soft priority.**

---

## 1. GPU-accelerated camera application on Bubbaloop

**Description**
Build a real-time camera application on Bubbaloop that showcases GPU-accelerated image processing on edge hardware (e.g., Jetson Orin). You choose the application — bird's-eye view transform for a self-driving scenario, real-time panorama stitching, multi-camera surround view — but it must run live on a GPU-equipped device and demonstrate a clear speedup over CPU.

The GPU kernels and any new functionality you write must be contributed to kornia-rs (kornia-tensor, kornia-imgproc, etc.) so the community benefits. You choose the GPU technology (CubeCL, native CUDA, etc.) but it must be implemented in Rust.

**Expected Outcomes**
- A working Bubbaloop application with live camera input, running on edge GPU hardware
- GPU implementations for the image processing operations your application requires, contributed to kornia-rs
- Benchmarks comparing GPU vs CPU performance
- Video demo of the application running on target hardware

**Resources**
- CubeCL (Rust GPU compute): https://github.com/tracel-ai/cubecl
- Rust std on GPU (Vectorware blog): https://www.vectorware.com/blog/rust-std-on-gpu/
- CUDA Toolkit docs: https://docs.nvidia.com/cuda/
- Bubbaloop repository: https://github.com/kornia/bubbaloop
- kornia-rs repository: https://github.com/kornia/kornia-rs

**Possible Mentors**: Edgar Riba, Jian Shi, Christie Purackal

**Difficulty**: Hard

**Duration**: 350 hours

---

## 2. Local vision-language model application on Bubbaloop

**Description**
Build a Bubbaloop application that showcases local vision-language model inference on embedded hardware (e.g., Jetson Orin). The goal is to demonstrate the fastest possible local VLM experience — choose a model (e.g., Qwen), optimize inference for your target device, and build an application around it (scene understanding, visual Q&A for a robot, image captioning pipeline, etc.).

New VLM integrations and inference backends must be contributed to kornia-rs (kornia-vlm, etc.) so the community benefits.

**Expected Outcomes**
- A working Bubbaloop application demonstrating local VLM inference on embedded hardware
- VLM integration and optimized inference backend contributed to kornia-rs
- Benchmarks (latency, throughput, memory) across runtime configurations
- Video demo of the application running on target hardware

**Resources**
- ONNX Runtime TensorRT Execution Provider: https://onnxruntime.ai/docs/execution-providers/TensorRT-ExecutionProvider.html
- ONNX-TensorRT backend: https://github.com/onnx/onnx-tensorrt
- Kornia (PyTorch) project: https://github.com/kornia/kornia
- Bubbaloop repository: https://github.com/kornia/bubbaloop
- kornia-rs repository: https://github.com/kornia/kornia-rs

**Possible Mentors**: Edgar Riba, Miquel Farré

**Difficulty**: Medium–Hard

**Duration**: 350 hours

---

## 3. kornia-slam: robust visual-inertial SLAM

**Description**
Build a robust visual-inertial SLAM system on top of the existing kornia-slam crate. The primary goal is a battle-tested SLAM pipeline — odometry, mapping, and relocalization — evaluated rigorously across multiple datasets (EuRoC, TUM-VI, etc.) and challenging scenarios (fast motion, low texture, lighting changes, dynamic objects). The system must demonstrate competitive trajectory accuracy (ATE/RPE) and reliable tracking under stress.

Secondary goals include serving the map via MCP so agents can query spatial state (current pose, nearby landmarks, spatial relationships), and exploring agentic approaches to SLAM — using agent sandboxes to tune, swap, or improve SLAM subsystems at runtime (e.g., an agent that detects degraded feature matching and switches extraction strategy, or one that tunes bundle adjustment parameters based on observed residuals).

Contributions must land in kornia-slam and kornia-rs (kornia-3d, kornia-imgproc, etc.).

**Expected Outcomes**
- A robust visual-inertial SLAM system integrated into kornia-slam
- Comprehensive evaluation on multiple SLAM benchmarks with published results
- Robustness testing across challenging real-world scenarios
- Video demo of the system running on target datasets
- *(Secondary)* Map served via MCP — agents can query current pose, nearby landmarks, and spatial relationships
- *(Secondary)* Exploration of agentic SLAM concepts (subsystem monitoring, strategy switching, parameter tuning)

**Resources**
- kornia-slam repository: https://github.com/kornia/kornia-slam/tree/develop
- SLAM Handbook: https://github.com/SLAM-Handbook-contributors/slam-handbook-public-release
- Bubbaloop repository: https://github.com/kornia/bubbaloop
- kornia-rs repository: https://github.com/kornia/kornia-rs

**Possible Mentors**: Christie Purackal, Dmytro Mishkin, Edgar Riba

**Difficulty**: Hard

**Duration**: 350 hours

---

## 4. Simulated robot application on Bubbaloop (MuJoCo)

**Description**
Design and build a simulated robot application using Bubbaloop and MuJoCo. You choose the application — a manipulation task, navigation in a simulated environment, multi-agent coordination — but it must run end-to-end in simulation with Bubbaloop managing the agent and sensor pipeline. The foundational MuJoCo-Bubbaloop integration will be supported by a mentor; your focus is on the application layer, training/evaluation loops, and demonstrating results.

Contributions must land in Bubbaloop and/or kornia-rs so the community benefits.

**Expected Outcomes**
- A working simulated robot application running on Bubbaloop + MuJoCo
- Reproducible training and evaluation loops
- Benchmarks and performance analysis
- Contributions to Bubbaloop's simulation stack
- Video demo of the application running in simulation

**Resources**
- MuJoCo: https://mujoco.org/
- Bubbaloop repository: https://github.com/kornia/bubbaloop
- kornia-rs repository: https://github.com/kornia/kornia-rs

**Possible Mentors**: Edgar Riba, Jian Shi, Gerard Espona

**Difficulty**: Medium–Hard

**Duration**: 350 hours

---

## 5. Bubbaloop application for robotics or IoT

**Description**
Build a real-world Bubbaloop application on a robot or IoT device. You choose the platform and application — a mobile robot with camera and sensors, a smart camera system, an IoT monitoring setup — but it must run on real hardware with Bubbaloop managing the agent pipeline end-to-end.

This is the broadest project: not everyone has a robot, and IoT devices (cameras, environmental sensors, etc.) are equally valid platforms. What matters is a working application on real hardware that demonstrates Bubbaloop's value as a runtime.

Contributions must land in Bubbaloop and/or kornia-rs so the community benefits. Areas that would be particularly valuable include node monitoring and observability tooling (currently CLI-only with limited visibility into node state).

**Expected Outcomes**
- A working Bubbaloop application running on real hardware (robot or IoT device)
- Contributions to Bubbaloop (node APIs, monitoring, hardware integration, etc.)
- Benchmarks and real-world performance analysis
- Video demo of the application running on target hardware

**Resources**
- Bubbaloop repository: https://github.com/kornia/bubbaloop
- kornia-rs repository: https://github.com/kornia/kornia-rs

**Possible Mentors**: Edgar Riba, Jian Shi, Luis Ferraz, Miquel Farré

**Difficulty**: Medium–Hard

**Duration**: 350 hours

---

## General Evaluation Criteria

- **Agency**: initiative, independent problem-solving, driving toward a goal without hand-holding
- **Code quality**: idiomatic Rust, clean APIs, tests, and documentation are non-negotiable
- **Tangible results**: benchmarks, performance comparisons, working demos on real hardware or datasets
- **Understanding**: ability to explain every design decision and line of code you submit
- **Reproducibility**: scripts, datasets, and/or instructions to validate results
- **Impact**: contributions that land upstream and benefit kornia-rs users and downstream projects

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
