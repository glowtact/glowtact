# GlowTact

Official hardware guides and software library for GlowTact:
Simple and Compact Vision-Based Tactile Sensing with High
Sensitivity and Spatial Resolution.

[Project Website](https://glowtact.github.io/) |
[Paper](https://arxiv.org/abs/2609.32471)
This repository provides hardware assembly tutorials, software tools, and documentation for building and using GlowTact sensors. The software library supports camera streaming, tactile image processing, 3D reconstruction, force estimation, fisheye correction, and shear tracking.


## Table of Contents

- [Hardware Assembly](#hardware-assembly)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Calibration](#calibration)
- [3D Shape Reconstruction](#3d-shape-reconstruction)
- [Force Estimation](#force-estimation)
- [Shear Tracking](#shear-tracking)
- [Documentation](#documentation)
- [Library Overview](#library-overview)
- [Citation](#citation)
  
## Hardware Assembly

Follow our step-by-step tutorial to build your own 
GlowTact flat sensor, from material preparation and 
gel casting to sensor assembly and your first tactile image.

| Resource | English | 中文 |
|----------|---------|------|
| Video Tutorial | [YouTube](https://www.youtube.com/watch?v=nVRTJqMLo5k) | Bilibili (Coming Soon) |
| Written Guide | [English](docs/tutorial/tutorial_en.md) | [中文](docs/tutorial/tutorial_zh.md) |


## Installation

### Requirements

- Python 3.9 or later
- NumPy, OpenCV, and PyYAML

### Install from Source

```bash
git clone https://github.com/glowtact/glowtact.git
cd glowtact
pip install -e .
```

### Optional Dependencies

For 3D visualization and rendering:

```bash
pip install -e ".[render]"
```

For USB camera auto-discovery on Linux:

```bash
pip install -e ".[udev]"
```

For development and testing:

```bash
pip install -e ".[dev]"
pytest
```
## Installation

Create a conda environment (Python >= 3.9):

```bash
conda create -n glowtact python=3.10
conda activate glowtact
```

Clone the repository and install:

```bash
git clone https://github.com/glowtact/glowtact.git
cd glowtact
pip install -e .
```

Optional dependencies:

```bash
pip install -e ".[render]"  # 3D visualization and rendering
pip install -e ".[udev]"    # USB auto-discovery (Linux only)
```


## Quick Start

Connect the GlowTact sensor via USB.

### 1. Detect the Camera

```bash
glowtact-camera list
```

### 2. Live Visualization

```bash
glowtact-camera view --diff dark
```

Press `b` to set the baseline with no contact, `s` to save an image, and `q` to quit.

### 3. Data Capture

```bash
glowtact-camera capture -d ./captures
```

For more details, see the [Sensor Usage Guide](docs/glowtact_sensor.md).


## Calibration

### 1. Camera Calibration

Calibrate the camera to correct fisheye distortion and obtain
geometrically rectified tactile images.

### 2. Depth Calibration

Calibrate the relationship between image darkening and
indentation depth using spherical indenters with known geometry.


## 3D Shape Reconstruction

GlowTact reconstructs 3D contact geometry from image darkening
using a calibrated depth lookup table (LUT).

### Offline Reconstruction

```bash
glowtact-reconstruct depth snapshots/ --from-diff --calib glowtact_depth_calib.npz
```

### Real-Time Reconstruction

```bash
glowtact-reconstruct realtime --camera 1bcf:28c4 --calib glowtact_depth_calib.npz
```



## Force Estimation

GlowTact estimates normal contact force from tactile image
darkening using a calibrated force model.

- Force calibration
- Normal force estimation

## Shear Tracking

GlowTact supports shear-field tracking from tactile image
sequences using optical flow and image registration methods.

For implementation details and evaluation, see the
[Shear Tracking Guide](docs/glowtact_shear.md).




## Documentation

- [Sensor Usage](docs/glowtact_sensor.md)
- [Shear Tracking](docs/glowtact_shear.md)
- [Image Processing Pipeline](docs/pipeline_params.md)

## Library Overview

| Module | Function |
|--------|----------|
| `glowtact.camera` | Camera streaming and data capture |
| `glowtact.diffio` | Tactile difference imaging |
| `glowtact.depth` | Depth calibration and estimation |
| `glowtact.reconstruct` | 3D shape reconstruction |
| `glowtact.undistort` | Camera calibration and rectification |
| `glowtact.force` | Normal force estimation |
| `glowtact.shear` | Shear-field tracking |

For a complete module reference, see the
[Library Reference](docs/library_reference.md).


## Citation

If you use GlowTact in your research, please cite:

```bibtex
@misc{ma2026glowtact,
  title={GlowTact: Simple and Compact Vision-Based Tactile Sensing with High Sensitivity and Spatial Resolution},
  author={Ma, Yuxiang and Tippur, Megha and Ye, Pengfei and Liu, Sandra Q. and Chen, Haonan and Cottrell, Francis Richard and Adelson, Edward},
  year={2026},
  eprint={2609.32471},
  archivePrefix={arXiv},
  primaryClass={cs.RO}
}
```
