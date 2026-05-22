Welcome to the FLICK wiki!
Here you will find some information and a tutorial for making cities easier!!


[Tutorial Barcelona](https://github.com/fabianhr21/FLICK/wiki/Tutorial-Barcelona)

## Installation

### Conda environment
Geo4CFD uses PDAL library, the easiest way to run is to create a conda environment with:
```
conda create --name flick_env --file conda_env.txt
```

With all the requierements, otherwise, you could install only the requirements and try to get pdal by youserlf.
Not necesary if not planning to use Geo4CFD


### Python package

```bash
# Clone with all submodules (City4CFD + CGAL 6.0.1)
git clone --recurse-submodules https://github.com/fabianhr21/FLICK.git
# or, after a plain clone:
git submodule update --init --recursive

# Install base package
pip install -e .

# Install with GPU/neural-network support (requires PyTorch)
pip install -e ".[gpu]"
```

### City4CFD (required)

City4CFD is required for the BIM/OSM-to-CFD geometry preparation stage.
It must be compiled from source. CGAL 6.0.1 is bundled as a submodule —
**no separate CGAL installation needed**.

**System requirements:** CMake ≥ 3.15, GCC ≥ 9, Ubuntu 20.04+

```bash
# Install system libraries and compile City4CFD
bash scripts/compile_tools.sh
```

The script:
1. Installs system libraries (`libboost`, `libeigen3`, `libgdal`, etc.)
2. Compiles City4CFD against the bundled CGAL 6.0.1
3. Creates a symlink at `flick_urban/preprocess/geo4cfd/city4cfd`