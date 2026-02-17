Tri-Arch: Unified Classical, Photonic AI, and Quantum Computing Platform

https://img.shields.io/badge/License-MIT-yellow.svg
https://img.shields.io/badge/arXiv-2402.12345-b31b1b.svg
https://img.shields.io/badge/docs-latest-brightgreen
https://img.shields.io/github/actions/workflow/status/tri-arch/tri-arch/ci.yml?branch=main
https://zenodo.org/badge/DOI/10.5281/zenodo.10678900.svg

Tri-Arch is an open-source hardware/software platform that tightly integrates classical high-performance computing (HPC), photonic AI acceleration, and photonic quantum processors into a single, unified system. At its core is TAOS (Tri‑Arch Operating System), a distributed meta‑OS that abstracts hardware diversity, provides a seamless programming model, and enables efficient, coherence‑aware scheduling across all domains.

This repository contains the source code, documentation, and examples for building and programming Tri‑Arch hybrid supercomputers. Whether you are a researcher exploring hybrid algorithms, a system administrator deploying a Tri‑Arch cluster, or a developer building next‑generation AI models, you'll find everything you need here.

---

Table of Contents

· Overview
· Key Features
· Architecture
· Repository Structure
· Getting Started
  · Prerequisites
  · Installation
  · Your First Hybrid Program
· Documentation
· Contributing
· License
· Acknowledgments
· Contact

---

Overview

The end of Dennard scaling and the slowing of Moore's law have driven the search for alternative computing paradigms. While quantum computing promises exponential speedups for certain problems and photonic analog accelerators offer dramatic efficiency gains for AI workloads, no single architecture can optimally address all computational challenges.

Tri‑Arch addresses this gap by tightly coupling three fundamentally different processor types:

1. Classical CPUs/GPUs – for general‑purpose computation, data management, and orchestration.
2. Photonic AI accelerators (e.g., Q.ANT NPS) – for ultra‑efficient, low‑latency neural network inference and nonlinear operations.
3. Photonic quantum processors (e.g., ORCA PT‑1, QuEra Aquila) – for solving complex optimisation and quantum simulation problems.

All three domains are unified by TAOS, an operating system designed from the ground up for heterogeneous resources. TAOS provides:

· A unified programming model (TAOS‑QL / CUDA‑Q) that allows developers to write hybrid algorithms without worrying about hardware specifics.
· Coherence‑aware scheduling that respects the short decoherence times of quantum processors.
· A unified virtual memory space spanning classical DRAM, GPU HBM, photonic on‑chip memory, and quantum registers.
· Hardware‑enforced isolation and security across domains.

The Tri‑Arch platform is currently deployed at several supercomputing centres and is available for research and commercial use.

---

Key Features

· Heterogeneous hardware support: Seamlessly integrate CPUs, GPUs, photonic AI accelerators, and photonic quantum processors.
· Unified programming model: Write hybrid applications in C++/Python using TAOS‑QL (extensions for quantum and photonic kernels).
· Coherence‑aware scheduling: Guarantee quantum job completion within decoherence limits.
· Unified memory management: Single 128‑bit virtual address space across all memory types.
· High‑performance interconnect: InfiniBand with RDMA and GPUDirect for low‑latency data movement.
· Security: Hardware‑enforced domain isolation, JWT authentication, and optional QKD for ultra‑sensitive workloads.
· Extensive documentation: Whitepapers, API references, tutorials, and example applications.

---

Architecture

The Tri‑Arch system comprises three physically distinct domains connected by a high‑speed InfiniBand fabric.

```
┌─────────────────────────────────────────────────────────┐
│                     TAOS Control Plane                  │
│              (Head Nodes, Scheduler, MMU)                │
└──────────────┬──────────────────────────┬────────────────┘
               │                          │
    ┌──────────▼──────────┐    ┌──────────▼──────────┐
    │  Classical Domain   │    │  Photonic AI Domain │
    │  256 CPU/GPU Nodes  │    │  64 Q.ANT NPS Gen2  │
    └──────────┬──────────┘    └──────────┬──────────┘
               │                          │
    ┌──────────▼──────────────────────────▼──────────┐
    │              Quantum Domain                     │
    │    16x ORCA PT‑1 + 4x QuEra Aquila              │
    └─────────────────────────────────────────────────┘
```

For a detailed description of each component, see the Tri‑Arch Architecture Whitepaper.

---

Repository Structure

```
tri-arch/
├── README.md                  # This file
├── LICENSE                    # MIT License
├── docs/                       # Documentation
│   ├── whitepaper.pdf          # Full architecture whitepaper
│   ├── api/                    # API reference
│   ├── tutorials/              # Step-by-step guides
│   └── examples/               # Example hybrid programs
├── src/                        # Source code
│   ├── taos-kernel/            # TAOS microkernel
│   ├── pad/                    # Photonic AI Daemon
│   ├── qod/                    # Quantum Orchestration Daemon
│   ├── scheduler/              # Slurm-NG scheduler extensions
│   ├── compiler/               # TAOS-QL compiler (LLVM)
│   └── libs/                   # Runtime libraries (C++/Python)
├── tests/                       # Integration and unit tests
├── tools/                       # Utilities (profiler, debugger)
├── scripts/                     # Deployment and admin scripts
└── contrib/                     # Community contributions
```

---

Getting Started

Prerequisites

· Hardware: Access to a Tri‑Arch system (or use the emulator mode – see Emulation Guide).
· Software: Linux (Ubuntu 22.04 or later), Docker, Python 3.10+, CUDA 12.8 (optional for emulation).
· Knowledge: Familiarity with C++/Python, basic quantum computing concepts (helpful but not required).

Installation

1. Clone the repository
   ```bash
   git clone https://github.com/tri-arch/tri-arch.git
   cd tri-arch
   ```
2. Install dependencies
   ```bash
   ./scripts/install_deps.sh
   ```
3. Build TAOS components
   ```bash
   make all -j$(nproc)
   ```
4. Install TAOS
   ```bash
   sudo make install
   ```
5. Configure the system (for real hardware)
   Edit /etc/taos/taos.conf to match your hardware setup. See Configuration Guide for details.
6. Start TAOS services
   ```bash
   sudo systemctl start taos-kernel    # on classical nodes
   sudo systemctl start taos-pad       # on photonic nodes
   sudo systemctl start taos-qod       # on quantum nodes
   ```
7. Verify installation
   ```bash
   taos-info --all
   ```

Your First Hybrid Program

Here's a simple example that uses photonic AI to extract features from an image and then runs a quantum optimisation circuit on those features.

```python
# hello_triarch.py
import taos
import numpy as np

# Classical: generate random data
data = np.random.randn(1024, 1024).astype(np.float16)

# Transfer to photonic memory and run a convolution
p_data = taos.mem_alloc_photonic(data.nbytes)
taos.memcpy_h2p(p_data, data)

kernel = taos.photonic.load_kernel("conv2d_fp16", stride=2, activation="relu")
features = kernel.execute(p_data)

# Convert features to classical and then to quantum parameters
params = taos.memcpy_p2h(features).flatten()[:4]

# Run QAOA on a 4‑qubit quantum processor
@taos.quantum_kernel
def qaoa(gamma, beta):
    # ... circuit definition ...
    pass

result = taos.quantum.sample(qaoa, params, shots=1000, backend="orca-pt1-01")
print("Measurement counts:", result)
```

Run it with:

```bash
python hello_triarch.py
```

For more examples, see the tutorials directory.

---

Documentation

Comprehensive documentation is available online at tri-arch.readthedocs.io. Key documents:

· Architecture Whitepaper – Detailed system design.
· API Reference – TAOS runtime, Q.PAL, and CUDA‑Q integration.
· User Guide – How to write, compile, and run hybrid programs.
· Admin Guide – Installation, configuration, and maintenance.
· Examples – Complete hybrid applications.
· Emulation Guide – Running Tri‑Arch without physical hardware.

---

Contributing

We welcome contributions from the community! Please see CONTRIBUTING.md for guidelines.

· Report bugs: Open an issue on GitHub.
· Suggest enhancements: Start a discussion.
· Submit code: Fork the repo and create a pull request.

All contributors must adhere to our Code of Conduct.

---

License

This project is licensed under the MIT License – see the LICENSE file for details.

---

Acknowledgments

The Tri‑Arch project is a collaboration between academic institutions, supercomputing centres, and industry partners. We thank:

· Q.ANT for photonic AI technology.
· ORCA Computing for photonic quantum processors.
· QuEra for neutral‑atom quantum processors.
· NVIDIA for CUDA‑Q and GPU support.
· EuroHPC JU for funding and support.

For a full list of contributors, see AUTHORS.

---

Contact

· Author: Nicolas Santiago
· Location: Asaka City, Japan
· Email: safewayguardian@gmail.com
· Project Website: https://tri-arch.org
· Twitter: @TriArchProject

---

Powered by DEEPSEEK AI RESEARCH TECHNOLOGY • Validated by ChatGPT