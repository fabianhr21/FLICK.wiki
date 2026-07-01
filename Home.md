Welcome to the FLICK wiki!
Here you will find some information and a tutorial for making cities easier!!


[Tutorial Barcelona](https://github.com/fabianhr21/FLICK/wiki/Tutorial-Barcelona)


## Of the current work
Until now, the wind neural network has demonstrated good accuracy in the dataset, as Calafell et al.1 describe in their publication. Furthermore, The model has proven to be easy and adaptable to different geometries and contextual windows.

As part of the new extension of the research and applications, we have found that the Neural Network can make inferences on much bigger domains than the ones it was trained on. As shown in the next picture.
image

<img width="486" height="390" alt="image" src="https://github.com/user-attachments/assets/0ae35912-8368-4222-9311-be7a9e5ce450" />

Furthermore, a comparison was made the comparission between high-fidelity simulations performed with SOD2D. The solver has been
validated over idealized<sup>3</sup> and realistic<sup>4,</sup><sup>5</sup> urban configurations.
<img width="1790" height="427" alt="image" src="https://github.com/user-attachments/assets/7e04ff63-facd-4ece-aea3-a28974124ec8" />

Even though the structure of the field seems very similar, the average error is ~40%, and the error is attributed to the complete change in the geometry, as the unseen geometry differs from the geometries on which the model was trained. Currently, some extensive work is being done on improving the dataset and obtaining a more comprehensive dataset.

[1] Calafell Sandiumenge, Joan and Bustillo, Jaime and Mateu Armengol, Jan and Gómez, Samuel and Ramírez Jávega, Francisco and Lehmkuhl, Oriol, Building a General and Data-Efficient Convolutional Neural Network-Based Model for Fast Urban Flow Estimation. Available at SSRN: https://ssrn.com/abstract=5970896 or http://dx.doi.org/10.2139/ssrn.5970896

[2] Teng, M., Duró Diaz, J. M., Mestres, E., Muela Castro, J., Lehmkuhl, O., & Rodriguez, I. (2025). Atmospheric boundary layer over urban roughness: Validation of large-eddy simulation. Physics of Fluids, 37(6). https://pubs.aip.org/aip/pof/article/37/6/065129/3349087

[3] Teng, M., Duro, J. M., Munoz, N., Mestres, E., Muela, J., Lehmkuhl, O., & Rodriguez, I. (2025). Toward high-fidelity simulations of urban flows: mean-flow statistics. In ICHMT DIGITAL LIBRARY ONLINE. Begel House Inc. https://www.dl.begellhouse.com/references/1bb331655c289a0a,7224fbfa56c3c688,526111d85f38377b.html

[4] Rodríguez, I., Duró, J. M., Mestres, E., Teng, M., & Lehmkuhl, O. (2025). Impact of Wind Direction on Flow Over a Realistic Urban Area: A Large-Eddy Simulation Study. arXiv preprint arXiv:2510.11247. https://arxiv.org/abs/2510.11247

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