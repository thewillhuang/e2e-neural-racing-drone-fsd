# E2E Neural Racing Drone FSD

[![CI](https://github.com/thewillhuang/e2e-neural-racing-drone-fsd/actions/workflows/ci.yml/badge.svg)](https://github.com/thewillhuang/e2e-neural-racing-drone-fsd/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/downloads/)

**End-to-end neural end-to-end flight stack for autonomous racing drones.** From pixels on the camera to motor commands — a single neural network trained via behavior cloning and reinforcement learning, deployed on a custom quadcopter with an NVIDIA Jetson Nano companion computer.

---

## Overview

This repository contains the complete open-source platform for the **E2E Neural Racing Drone FSD**, covering:

- **Model** — Neural network architecture (CNN + temporal fusion), training pipeline (BC → RL fine-tuning), and model export (ONNX / TensorRT)
- **Deployment** — Real-time inference engine for Jetson Nano with TensorRT acceleration
- **Simulation** — NVIDIA Isaac Sim environment with domain-randomized racing tracks and aerial physics
- **Firmware** — ESP32-S3 flight controller firmware with MAVLink bridge and failsafe logic
- **Documentation** — Quick start guide, hardware BOM, calibration procedures, and contribution guidelines

## Quick Start

```bash
# Clone the repo
git clone https://github.com/thewillhuang/e2e-neural-racing-drone-fsd.git
cd e2e-neural-racing-drone-fsd

# Set up Python environment
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Download pretrained model
# See docs/quick-start.md for options (HuggingFace, Git LFS, GitHub Releases)
```

**From zero to first flight in under 1 hour** — see the [Quick Start Guide](docs/quick-start.md).

## Repository Structure

```
├── model/                  # Neural network architecture & training
│   ├── config/             # Training and model configs (YAML)
│   ├── nets/               # Network definitions (CNN, temporal fusion)
│   ├── training/           # Behavior cloning + RL training scripts
│   ├── export/             # ONNX / TensorRT export pipeline
│   └── checkpoints/        # Pretrained weights (via Git LFS)
├── deployment/             # Jetson Nano inference engine
│   ├── engine/             # C++/Python inference with TensorRT
│   ├── bridge/             # MAVLink communication to flight controller
│   └── scripts/            # Deployment automation
├── simulation/             # Isaac Sim environment
│   ├── usd/                # 3D assets (drone, tracks, gates)
│   ├── python/             # Simulation scripts and domain randomization
│   └── config/             # Simulator configuration
├── firmware/               # ESP32-S3 flight controller
│   ├── src/                # FreeRTOS-based control loop
│   ├── lib/                # Sensor drivers, MAVLink, PID
│   └── test/               # Hardware-in-the-loop tests
├── data/                   # (via Git LFS) Expert flight recordings
├── docs/                   # Documentation
│   ├── quick-start.md      # From zero to flying in 1 hour
│   ├── hardware-bom.md     # Full parts list with cost estimate
│   ├── jetson-nano-and-calibration.md
│   └── prerequisites-esp32-flashing.md
├── .github/                # Issue templates & CI workflows
├── LICENSE                 # MIT License
└── CONTRIBUTING.md         # Contribution guidelines
```

## Key Features

- **End-to-end neural pilot** — Single network maps camera pixels directly to motor commands; no classical perception or control pipeline.
- **Sim-to-real transfer** — Train entirely in Isaac Sim with domain randomization; deploy to physical hardware without re-training.
- **Real-time inference** — TensorRT-optimized model runs at 90+ FPS on Jetson Nano (INT8 precision).
- **Open hardware** — Full BOM under $4,000 all-in; 3D-printable frame; hobby-grade off-the-shelf parts.
- **Swarm-ready** — Architecture supports multiple drones with shared radio link and coordinated navigation.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

## Community

- **Discord** — [Join our server](https://discord.gg/e2e-racing-drone)
- **Discussions** — Use [GitHub Discussions](https://github.com/thewillhuang/e2e-neural-racing-drone-fsd/discussions) for questions and show-and-tell
- **Issues** — Report bugs or request features via [GitHub Issues](https://github.com/thewillhuang/e2e-neural-racing-drone-fsd/issues)
