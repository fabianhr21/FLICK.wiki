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

## CGAL for City4CFD
CGAL can be directly downloaded from the [release page](https://github.com/CGAL/cgal/releases/tag/v6.0.1) (-library). No install is necessary, only the path to the unzipped folder is required.

The project uses CMake to generate makefiles, so make sure it is also installed.

To build City4CFD, do the following:

```bash
mkdir build && cd build
cmake .. -DCGAL_DIR=/path/to/cgal/dir
make
./city4cfd
```
This process is already incorporated in the compile_tools.sh, you just need to download CGAL and unzip in City4CFD folder.
