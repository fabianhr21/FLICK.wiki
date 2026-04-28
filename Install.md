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

```bash
bash scripts/compile_tools.sh
```