# signed-heat-demo-3d

C++ demo for [signed-heat-3d](https://github.com/nzfeng/signed-heat-3d).

For visualization, the solution is solved on a background tet mesh or grid, which you do _not_ need to supply yourself -- the program discretizes the domain for you, and you just need to supply the geometry to which you'd like the signed distance. 

Documentation is at [nzfeng.github.io/signed-heat-3d](nzfeng.github.io/signed-heat-3d)

If you're interested in a Python version, [the documentation](nzfeng.github.io/signed-heat-3d) also includes install instructions for the corresponding Python library & demo.

![teaser image](media/teaser.png)

If this code contributes to academic work, please cite as:
```bibtex
@article{Feng:2024:SHM,
    author = {Feng, Nicole and Crane, Keenan},
    title = {A Heat Method for Generalized Signed Distance},
    year = {2024},
    issue_date = {July 2024},
    publisher = {Association for Computing Machinery},
    address = {New York, NY, USA},
    volume = {43},
    number = {4},
    issn = {0730-0301},
    url = {https://doi.org/10.1145/3658220},
    doi = {10.1145/3658220},
    journal = {ACM Trans. Graph.},
    month = {jul},
    articleno = {92},
    numpages = {19}
}
```

## Getting started

This project depends on [signed-heat-3d](https://github.com/nzfeng/signed-heat-3d) and [geometry-central](https://geometry-central.net/), and uses [Polyscope](http://polyscope.run/) for visualization. These dependencies are added as git submodules, so copies will be downloaded locally when you clone this project as below.

```
git clone --recurse-submodules https://github.com/nzfeng/signed-heat-demo-3d.git
cd signed-heat-demo-3d
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release .. # use `Debug` mode to enable checks
make -j8 # or however many cores you want to use
bin/main /path/to/mesh
```
A Polyscope GUI will open.

If you do not clone recursively, some submodules or sub-submodules will not clone. (In particular, you may get errors about missing `CMakeLists.txt` files.) Initialize/update these submodules by running `git submodule update --init --recursive` or `git submodule update --recursive`.

Linear solves are accelerated using the algebraic multigrid library [AMGCL](https://amgcl.readthedocs.io/en/latest/), which (unfortunately) requires Boost. If you do not want to use Boost, use `cmake -DSHM_NO_AMGCL=On` to compile to a program without AMGCL but with solve times \~5x slower (more or less for larger/smaller problems). Force use of AMGCL via `cmake -DSHM_NO_AMGCL=Off`.

Boost can be installed on macOS using `brew install boost`, and the necessary modules on Ubuntu using
```
sudo apt-get -y update
sudo apt-get -y install libboost-dev libboost-test-dev libboost-program-options-dev libboost-serialization-dev
```
Windows users should probably follow the instructions on the [Boost website](https://www.boost.org/releases/latest/).

# Mesh & point cloud input

## File formats
An input mesh may be an `obj`, `ply`, `off`, or `stl`. See [the geometry-central website](https://geometry-central.net/surface/utilities/io/#reading-meshes) for up-to-date information on supported file types.

An input point cloud should be specified using point positions and normals. Some example files, with extension `.pc`, are in the `data` directory.

The algorithm is robust to self-intersections, holes, and noise in the input geometry, and to a certain amount of inconsistent normal orientations.

# Usage

In addition to the mesh file, you can pass several arguments to the command line, including flags which are also shown as options in the GUI.

|flag | usage | purpose|
| ------------- |-------------|-------------|
|`--g`, `--grid`| `--g`, `--grid` | Solve on a background grid. By default, the domain will be discretized as a tet mesh. |
|`--V`, `--verbose`| `--V`, `--verbose`| Verbose output. Off by default.|
|`--h`| `--h=64`, `--h=64,64,128` `--h 64, 32, 128`| 3D vector specifying the tet/grid spacing, with larger values indicating more refinement. If solving on a grid, this corresponds to the number of nodes along each dimension. Default values are $2^{5}$.|
|`--b`| `--b=0., 0., 0., 1., 1., 1.`, `--b 0., 0., 0., 1., 1., 1.`| Specify the 3D positions of the minimum and maximum corners of the computational domain (in that order), which is assumed to be an axis-aligned rectangular prism. If not specified, the size of the domain will be automatically computed so as to encompass the input source geometry.|
|`--l`, `--headless`| `--l`, `--headless`| Don't use the GUI, and automatically solve for & export the generalized SDF.|
|`--help`| `--help`| Display help. |

# Output

Polyscope lets you inspect your solution on the interior of the domain by adding [_slice planes_](https://polyscope.run/features/slice_planes/). In this program, you can also contour your solution, and export isosurfaces as OBJ files.

# User tips

1. There are still several further obvious areas of performance improvement, described in the README of [signed-heat-3d](https://github.com/nzfeng/signed-heat-3d).

2. Be aware of the method's dependency on meshing: for example, the resulting SDF will probably not look great if you only use a 2 x 2 x 2 grid (that's only 8 samples total of the SDF --- not enough to capture beyond the coarsest of details.)

3. Relatedly, note that adaptive grid-based meshing has not yet been implemented, though the tetrahedral meshing _is_ adaptive (may be relevant if using this library for surface reconstruction in particular).

<p align="center" width="100%">
<img src="https://github.com/nzfeng/signed-heat-3d/blob/main/media/GridVsTetrahedral.png" width=50%/>
</p>

To gain an understanding of what this entails: in the above figure, the tet mesh discretization of the volumetric domain yields more faithful reconstruction than using a grid with a similar number of degrees of freedom (DOFs), since its DOFs are adapted to the input. A tet mesh can also be made to be constrained to the input shape boundary, enabling exact enforcement of zero set constraints. (On the other hand, the far-field accuracy of the SDF on the tet mesh is lower where tets are coarser.) Contributions to `signed-heat-3d` are welcome.

4. The library also only uses standard marching cubes and marching tets to contour (extract) level set surfaces of the resulting SDF. Better reconstruction can be obtained by using e.g. dual contouring --- though it's totally possible to feed the results to any contouring algorithm of your choice, and contributions to the library itself are also welcome!
