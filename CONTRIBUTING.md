# Contributing to E2E Neural Racing Drone FSD

Thank you for your interest in contributing to the E2E Neural Racing Drone FSD platform! We welcome contributions of all kinds — code, data, models, documentation, hardware designs, and more.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
  - [Report a Bug](#report-a-bug)
  - [Request a Feature](#request-a-feature)
  - [Submit Code Changes](#submit-code-changes)
- [Development Workflow](#development-workflow)
  - [Branching Strategy](#branching-strategy)
  - [Commit Messages](#commit-messages)
  - [Code Style](#code-style)
  - [Testing](#testing)
- [Contributing Data](#contributing-data)
- [Contributing Models](#contributing-models)
- [Contributing Hardware Designs](#contributing-hardware-designs)
- [Pull Request Process](#pull-request-process)
- [Getting Help](#getting-help)

## Code of Conduct

This project adheres to the [Contributor Covenant](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

## Getting Started

1. **Fork the repository** on GitHub.
2. **Clone your fork:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/e2e-neural-racing-drone-fsd.git
   cd e2e-neural-racing-drone-fsd
   ```
3. **Set up a development environment:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements-dev.txt
   pre-commit install   # Install linting hooks
   ```
4. **Create a branch** for your changes:
   ```bash
   git checkout -b feature/my-feature
   ```

## How to Contribute

### Report a Bug

Open a [Bug Report](https://github.com/thewillhuang/e2e-neural-racing-drone-fsd/issues/new?template=bug_report.yml) and include:

- **Hardware configuration** — drone build, flight controller, companion computer, camera model
- **Software versions** — commit SHA, Python version, TensorRT / CUDA versions
- **Reproduction steps** — what you did, what happened, what you expected
- **Logs / screenshots** — console output, flight logs, error traces (sanitize any credentials)

### Request a Feature

Open a [Feature Request](https://github.com/thewillhuang/e2e-neural-racing-drone-fsd/issues/new?template=feature_request.yml) and describe:

- **What problem does this solve?** — be specific about the use case
- **Describe the solution** — what should happen
- **Alternatives considered** — what else you've thought about
- **Relevant domain** — model architecture, training pipeline, deployment, simulation, firmware, hardware

### Submit Code Changes

1. Ensure your code follows our [style guide](#code-style).
2. Write or update tests for your changes.
3. Run the full test suite locally.
4. Submit a pull request with a clear description of your changes.

## Development Workflow

### Branching Strategy

- `main` — stable, release-ready code. All commits must pass CI.
- `feat/*` — feature branches, merged via pull request.
- `fix/*` — bug fix branches.
- `docs/*` — documentation-only changes.

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short description>

[optional body]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`.
Scopes: `model`, `deployment`, `simulation`, `firmware`, `docs`, `ci`, `data`.

### Code Style

- **Python:** Black (line length 88), isort, and flake8 (E9, F7, F8, W5). See `pyproject.toml`.
- **C++:** clang-format with LLVM style, 100-column limit.
- **YAML:** 2-space indentation, no tabs.
- **Markdown:** One sentence per line in source; render is standard.

Run the linter before committing:

```bash
black . && isort . && flake8
```

### Testing

- **Python unit tests:** `pytest tests/ -v`
- **Model validation:** `pytest tests/test_models/ -v` — validates checkpoint checksums and output shapes
- **Simulation tests:** `pytest tests/test_simulation/ -v` — run in headless mode
- **Firmware tests:** PlatformIO test runner (hardware-in-the-loop)

All tests must pass before a pull request is merged. New features should include tests.

## Contributing Data

Expert flight recordings are stored via [Git LFS](https://git-lfs.com/) under `data/`.

**To contribute flight data:**

1. Contact maintainers to discuss recording protocol and data format.
2. Record at least 5 minutes of stable manual flight with the standard camera/mount.
3. Export as ROS2 bag or HDF5 with the following fields:
   - `image` — 640×480 RGB, synchronized timestamps
   - `throttle`, `roll`, `pitch`, `yaw` — normalized to [-1, 1]
   - `imu` — accelerometer + gyroscope at 200 Hz
4. Compress and upload — we prefer shared hosting (Zenodo, HuggingFace Datasets) with a URL in the tracking file.

## Contributing Models

We encourage community model contributions that improve racing performance.

**Model submission checklist:**

- [ ] Checkpoint passes shape conformance tests (`tests/test_models/test_shapes.py`)
- [ ] Checkpoint checksum matches expected digest
- [ ] Forward pass matches reference output (seed-locked)
- [ ] Performance benchmark in simulation: lap time ≤ 1.2× baseline
- [ ] Training configuration and logs included

Submit via pull request with the checkpoint on HuggingFace Hub or shared storage. See `model/checkpoints/README.md` for registration format.

## Contributing Hardware Designs

All hardware modifications (3D-printable parts, frame changes, sensor mounts) belong under `hardware/`. Provide:

- CAD source files (STEP/Fusion 360) and STL exports
- BOM with part numbers and links
- Assembly instructions (photos or video preferred)
- A brief rationale for the modification

## Pull Request Process

1. **Create a draft PR** early for visibility and discussion.
2. **Run CI** — all linting and test checks must pass (green badge).
3. **Request review** from at least one maintainer.
4. **Address review feedback** — keep the conversation focused.
5. **Squash merge** once approved — maintain a clean `main` history.
6. **Delete your branch** after merge.

## Getting Help

- **Discord** — [Join our community](https://discord.gg/e2e-racing-drone) for real-time help
- **Discussions** — [GitHub Discussions](https://github.com/thewillhuang/e2e-neural-racing-drone-fsd/discussions) for longer questions and ideas
- **Issue tracker** — for confirmed bugs and feature requests
- **Maintainers** — @thewillhuang (primary)

---

*Thank you for helping make autonomous neural racing drones accessible to everyone!*
