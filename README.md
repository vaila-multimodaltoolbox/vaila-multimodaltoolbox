# vailá Multimodal Toolbox 🤟🏾⚔️

<p align="center">
  <img src="vaila.png" alt="vailá Multimodal Toolbox Logo" width="160"/>
</p>
    
<p align="center">
  <a href="https://www.gnu.org/licenses/agpl-3.0.html"><img src="https://img.shields.io/badge/License-AGPLv3-blue.svg" alt="License: AGPLv3"></a>
  <img src="https://img.shields.io/badge/Python-3.12%2B-3776AB.svg" alt="Python 3.12+">
  <img src="https://img.shields.io/badge/Scripts-157%2B-success.svg" alt="157+ Scripts">
  <a href="https://arxiv.org/abs/2410.07238"><img src="https://img.shields.io/badge/arXiv-2410.07238-b31b1b.svg" alt="arXiv 2410.07238"></a>
  <a href="https://www.jove.com/t/69604/"><img src="https://img.shields.io/badge/JoVE-10.3791%2F69604-orange.svg" alt="JoVE Paper"></a>
</p>

<p align="center">
  <strong>Open-source, scientifically validated ecosystem for multimodal biomechanics and human movement analysis.</strong><br/>
  Zero licensing fees. Full source auditability. Built to replace proprietary black-box suites.
</p>

---

## 🧭 The Ecosystem at a Glance

| Repository | Primary Role | Core Highlights | Quick Start |
| :--- | :--- | :--- | :--- |
| **[vailá](https://github.com/vaila-multimodaltoolbox/vaila)** | **Multimodal Acquisition & Batch Pipeline Engine** | IMU, MoCap C3D, Markerless 2D/3D (YOLOv26 / SAM 3 / Sapiens2), EMG, Force Plates, GNSS, MEG/EEG, Treadmill LC, TUG, Jumps, GUI + CLI, CUDA/TensorRT/Metal GPU acceleration. | `curl -fsSL https://raw.githubusercontent.com/vaila-multimodaltoolbox/vaila/main/install_vaila_linux.sh \| bash` |
| **[mkvis3d](https://github.com/vaila-multimodaltoolbox/mkvis3d)** | **3D Viewer & Biomechanics Core** | Open alternative to Visual3D/Mokka: zero-dependency Canvas 3D viewer, native C3D reader (Intel/VAX/MIPS), Butterworth, Kabsch, ISB Grood & Suntay, Zeni gait events, Dumas/de Leva BSP, Force Plates 1–5, Newton-Euler inverse dynamics, `.vaila` format, Blender export. | `git clone https://github.com/vaila-multimodaltoolbox/mkvis3d && cd mkvis3d && uv sync && uv run mkvis3d gui` |
