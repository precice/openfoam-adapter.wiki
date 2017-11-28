OpenFOAM reads several configuration files, which are included in a [case directory](https://cfd.direct/openfoam/user-guide/case-file-structure/#x16-1220004.1). In [our tutorial](https://github.com/precice/openfoam-adapter/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate), for the Fluid participant, we see the [following files](https://github.com/precice/openfoam-adapter/tree/master/tutorials/CHT/flow-over-plate/buoyantPimpleFoam-laplacianFoam/Fluid):
* `0/`: State of the domain at time=0. In other words: the initial and boundary conditions.
    * `T`: Temperature field
    * `U`: Velocity
    * `alphat`: Turbulent thermal diffusivity
    * `epsilon`, `k`: Parameters of the k-epsilon turbulence model (disabled by default)
    * `nut`: Turbulent viscosity
    *  `p` and `p_rgh`: Pressure
* `constant/`: Model properties
    * `g`: Gravity
    * `thermophysicalProperties`: Properties of the thermophysical model (thermodynamics, transport, etc.)
    * `turbulenceProperties`: Properties of the turbulence model. By default it is set to laminar flow.
* `system/`: Solver properties
    * `blockMeshDict`: Mesh properties. The mesh is produced with the command `blockMesh`.
    * `controlDict`: Time step length, end time, output settings etc
    * `fvSchemes`: Finite Volume Schemes - the numerical schemes
    * `fvSolution`: Finite Volume Solution - the numerical solvers' parameters
* `Fluid.foam`: An empty file that serves as a reference to ParaView
* `precice-adapter-config.yml`: Our adapter's configuration file