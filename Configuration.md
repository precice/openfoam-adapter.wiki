In order to run a coupled simulation, you need to:
1. prepare a preCICE configuration file (described in the [preCICE configuration](https://github.com/precice/precice/wiki/Configuration)),
2. prepare an adapter's configuration file,
3. set the coupling boundaries in the OpenFOAM case,
4. load the adapter, and
5. start all the solvers normally, from the same directory, e.g. in two different terminals.

If you prefer, you may find an already prepared case in the [tutorials/](https://github.com/precice/openfoam-adapter/tree/master/tutorials) directory. See also the description of this case in our [Tutorial for CHT: Flow over a heated plate](https://github.com/precice/openfoam-adapter/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate).

You may skip the section _"Advanced configuration"_ in the beginning, as it only concerns special cases.


## The adapter's configuration file

The adapter is configured via the file `precice-adapter-config.yml`, which
needs to be present in the case directory. This file is a YAML file with the
following form:

```yaml
participant: Fluid

precice-config-file: /path/to/precice-config.xml

interfaces:
- mesh: Fluid-Mesh
  locations: faceCenters
  patches: [interface]
  write-data: Temperature
  read-data: Heat-Flux

CHTenabled: true
FSIenabled: false
```

The `participant` needs to be the same as the one specified in the `precice-config-file`,
which is the main preCICE configuration file. If the path is omitted,
precice-config.xml must be in the parent directory of the cases, where preCICE
is started from.

In the `interfaces`, a list with the coupled interfaces is provided.
The `mesh` needs to be the same as the one specified in the `precice-config-file`.
The `patches` specifies a list of the names of the OpenFOAM boundary patches that are
participating in the coupled simulation. These need to be defined in the files
included in the `0/` directory. 

The `locations` field is optional and its default value is `faceCenters` (with `faceCentres` also accepted), signifying that the interface mesh is defined on the cell face centers. The alternative option is `faceNodes`, which defines the mesh on the face nodes and is needed e.g. for reading displacements in an FSI scenario.

The values for `write-data` and `read-data`
for conjugate heat transfer
can be `Temperature`, `Heat-Flux`, `Sink-Temperature`,
or `Heat-Transfer-Coefficient`. Values like `Sink-Temperature-Domain1` are also allowed.
For a Dirichlet-Neumann coupling, the `write-data` and `read-data` can be
either (`Temperature`, `Heat-Flux`) or (`Heat-Flux`, `Temperature`).
For a Robin-Robin coupling, they can be either (`Heat-Transfer-Coefficient`, `Sink-Temperature`)
or (`Sink-Temperature`, `Heat-Transfer-Coefficient`).

For fluid-structure interaction, `write-data` can only be `Force` (with any postfix), while `read-data` can be `Displacement`, as well as `DisplacementDelta` (with any postfix).

The `CHTenabled` enables the conjugate heat transfer module (defaults to `false`). The `FSIenabled` enables the fluid-structure interaction module (defaults to `false`). One needs to activate at least one of them, even though using both at the same time has not been tested.

## Configuration of the OpenFOAM case

A few changes are required in the configuration of an OpenFOAM case, in order to specify the interfaces and load the adapter. For some solvers, additional parameters may be needed (see "advanced configuration").

### Boundary conditions

The type of the `read-data` needs to be in accordance with the respective boundary
conditions set for each field in the `0/` directory of the case.

Read the [OpenFOAM User Guide](https://cfd.direct/openfoam/user-guide/boundaries/) for more on boundary conditions.

#### CHT

* For `read-data: Temperature`, use `type fixedValue` for the `interface` in `0/T`.
OpenFOAM requires that you also give a (redundant) `value`, but the adapter
will overwrite it. ParaView uses this value for the initial time. As a placeholder, you can e.g. use the value from the internalField.
```c++
interface
{
    type            fixedValue;
    value           $internalField;
}
```

* For `read-data: Heat-Flux`, use `type fixedGradient` for the `interface` in `0/T`.
OpenFOAM requires that you also give a (redundant) `gradient`, but the adapter will overwrite it.
```c++
interface
{
    type            fixedGradient;
    gradient        0;
}
```
* For `read-data: Sink-Temperature` or `Heat-Transfer-Coefficient`, use
`type mixed` for the `interface` in `0/T`. OpenFOAM requires that you also give (redundant) values for
`refValue`, `refGradient`, and `valueFraction`, but the adapter will overwrite them.
```c++
interface
{
    type            mixed;
    refValue        uniform 293;
    valueFraction   uniform 0.5;
    refGradient     uniform 0;
}
```

#### FSI

* For `read-data: Displacement` or `DisplacementDelta`, you need the following: 
   * `type movingWallVelocity` for the interface (e.g. `flap`) in `0/U`,
   * `type fixedValue` for the interface (e.g. `flap`) in the `0/pointDisplacement`, and
   * `solver displacementLaplacian` in the `constant/dynamicMeshDict`.
 
```c++
// File 0/U
interface
{
    type            movingWallVelocity;
    value           uniform (0 0 0);
}

// File 0/pointDisplacement
interface
{
    type            fixedValue;
    value           $internalField;
}

// File constant/dynamicMeshDict
dynamicFvMesh       dynamicMotionSolverFvMesh;
motionSolverLibs    ("libfvMotionSolvers.so");
solver              displacementLaplacian;
```



### Load the adapter

To load this adapter, you must include the following in
the `system/controlDict` configuration file of the case:

```c++
functions
{
    preCICE_Adapter
    {
        type preciceAdapterFunctionObject;
        libs ("libpreciceAdapterFunctionObject.so");
    }
}
```
This directs the solver to use the `preciceAdapterFunctionObject` function object,
which is part of the `libpreciceAdapterFunctionObject.so` shared library.
The name `preCICE_Adapter` can be arbitrary.

***

## Advanced configuration

These additional parameters may only concern some users is special cases. Keep reading if you want to use nearest-projection mappings, an incompressible or basic solver for conjugate heat transfer, if you are using a solver with different variable names (e.g. a multiphase solver) or if you are trying to debug a simulation.

### Nearest-projection mapping
Support for nearest-projection mappings is detailed described in the [nearest-projection tutorial case](https://github.com/precice/openfoam-adapter/tree/master/tutorials/CHT/flow-over-plate/buoyantPimpleFoam-laplacianFoam_nearest-projection). Necessary changes in the adapter configuration file are repeated here for the sake of completeness. 

We have introduced a new boolean, to steer the evaluation of mesh connectivity:
```c++
interfaces:
- mesh: Solid-Mesh-Centers
  locations: faceCenters   # optional, defaults to faceCenters
  provideMeshConnectivity: false
  patches:
  - interface
  read-data: Temperature
- mesh: Fluid-Mesh-Nodes
  locations: faceNodes # optional, defaults to faceCenters
  provideMeshConnectivity: true
  patches:
  - interface
  write-data: Temperature
```
Note that `provideMeshConnectivity` can only be used with `locations: faceNodes`. Even if your data is associated to `faceCenters`, you can select `faceNodes` as locations type, since data is interpolated from faces to nodes. Also, connectivity is only needed and supported for write-data. Therefore, you need to split your interface in a 'read' and a 'write' part as shown above.

### Additional properties for some solvers

Some solvers may not read all the material properties that are required for a coupled simulation. These parameters need to be added in the OpenFOAM configuration files, but the solver does not need to read them.

#### Conjugate heat transfer

For conjugate heat transfer, the adapter assumes that a solver belongs to one of the following categories: _compressible_, _incompressible_, or _basic_. Most of the solvers belong in the _compressible_ category and do not need any additional information. The other two need one or two extra parameters, in order to compute the heat flux.

For **incompressible solvers** (like the buoyantBoussinesqPimpleFoam), you need to add the density and the specific heat in the `constant/transportProperties` file. For example:
```c++
rho              rho [ 1 -3  0  0 0 0 0 ] 50;
Cp               Cp  [ 0  2 -2 -1 0 0 0 ] 5;
```

For **basic solvers** (like the laplacianFoam), you need to add a constant conductivity in the `constant/transportProperties`:
```c++
DT               DT  [ 0  2 -1  0 0 0 0 ] 1;
k                k   [ 1  1 -3 -1 0 0 0 ] 100;
```
Do not delete the, already provided in the pure solver, `DT`, as `laplacianFoam` expects it.
The value of `k` is connected to the one of `DT`
and depends on the density (`rho [ 1 -3  0  0 0 0 0 ]`) and heat capacity (`Cp  [ 0  2 -2 -1 0 0 0 ]`). It needs to hold `DT = k / rho / Cp`.

#### Fluid-structure interaction

The adapter's FSI functionality supports both compressible and incompressible solvers.

For incompressible solvers, it tries to read uniform values for the kinematic viscosity and density from the `constant/transportProperties` dictionary:
```c++
nu              nu [ 0 2 -1 0 0 0 0 ] 1e-03;
rho             rho [1 -3 0 0 0 0 0] 1e-0;
```

### Additional parameters in the adapter's configuration file

Some optional parameters can allow the adapter to work with more solvers, whose type is not determined automatically, their fields have different names or they do not work well with some features of the adapter.

#### User-defined solver type

The adapter tries to automatically determine the solver type,
based on the dictionaries that the solver uses.
However, you may manually specify the solver type to be `basic`,
`incompressible` or `compressible` for a CHT simulation:

```yaml
solverType: compressible
```

This will force the adapter use the boundary condition implementations
for the respective type. Not such option is currently available for FSI simulations.

#### Parameters and fields with different names

The names of the parameters and fields that the adapter looks for
can be changed, in order to support a wider variety of solvers.
You may specify the following parameters in the adapter's configuration
file (the values correspond to the default values):

```yaml
# Temperature field
nameT: T
# transportProperties dictionary
nameTransportProperties: transportProperties
# thermal conductivity
nameKappa: k
# density
nameRho: rho
# heat capacity for constant pressure
nameCp: Cp
# Prandtl number
namePr: Pr
# turbulent thermal diffusivity
nameAlphat: alphat
```

#### Debugging

The adapter also recognises a few more parameters, which are mainly used in debugging or development.
These are optional and expect a `yes` or a `no` value. Some or all of these options may be removed in the future.

* `preventEarlyExit: No` prevents the adapter from setting the solver's `endTime` to infinity.
* `evaluateBoundaries: No` prevents the adapter from computing the values on the faces (from the values on the cell centers) after reading a checkpoint.
* `subcycling: No` disallows the subcycling and an error is reported in that case.
* `disableCheckpointing: Yes` prevents the adapter from adding any fields into the list of checkpointed fields.

The user can toggle debug messages at [build time](https://github.com/precice/openfoam-adapter/wiki/Building).

## Coupling OpenFOAM with 2D solvers

The adapter asks preCICE for the dimensions of the coupling data defined in the `precice-config.xml` (2D or 3D). It then automatically operates in either 3D (normal) or 2D (reduced) mode, with z-axis being the out-of-plane dimension. [Read more](https://github.com/precice/openfoam-adapter/pull/96).