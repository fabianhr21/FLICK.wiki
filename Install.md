## Installation

**1. Clone with submodules**

```bash
git clone https://github.com/fabianhr21/FLICK.git
cd FLICK
git submodule update --init --recursive
```

**2. Install Python package**

```bash
pip install -e .             # base
pip install -e .[gpu]        # + PyTorch/CUDA
```

**3. Compile external tools**
This will compile external modules City4CFD and pyQvarsi. If finding any troubles, you can refer to their respective repositories below.

```bash
bash scripts/compile_tools.sh
```

## External Dependencies (submodules)

| Submodule | URL | Purpose |
|-----------|-----|---------|
| City4CFD | https://github.com/tudelft3d/City4CFD | 3D urban geometry from LiDAR + 2D polygons |
| pyqvarsi | https://gitlab.com/ArnauMiro/pyQvarsi | CFD post-processing library |