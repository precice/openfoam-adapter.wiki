# Tutorial for a coupled simulation with OpenFOAM

This tutorial describes how to run a conjugate heat transfer coupled simulation with OpenFOAM. The files for this tutorial can be found in the [tutorials directory](https://github.com/precice/openfoam-adapter/tree/master/tutorials/CHT/flow-over-plate/buoyantPimpleFoam-laplacianFoam) and are prepared for OpenFOAM 5. [Newer versions are also known to work.](https://github.com/precice/openfoam-adapter/wiki/Notes-on-OpenFOAM)

You may also find [more tutorials on the preCICE wiki](https://github.com/precice/precice/wiki).

## Case setup

This scenario consists of one fluid and one solid participant and it is described by Vynnycky et al. [1].
A fluid enters in a channel with temperature 300K, where it comes in contact
with a solid plate, which is heated from below at a constant temperature of 310K.

[[https://github.com/precice/openfoam-adapter/wiki/images/tutorial/openfoam-openfoam_flat_plate_surface_T.png|alt=overview]]

This test case is two-dimensional, but because OpenFOAM is written for three-dimensional simulations, we run a quasi-2D simulation with three dimensional meshes with only one cell in y-direction.

A serial-implicit coupling is used, where the fluid participant reads heat fluxes
and the solid participant reads temperatures. Both participants can be executed either in serial or in parallel.

## Used solvers

Fluid flow: **OpenFOAM**, solver buoyantPimpleFoam. This is an open-source solver for transient, buoyant, turbulent flow of compressible fluids for ventilation and heat transfer.

Heat transfer on the solid: **OpenFOAM**, solver laplacianFoam. This is an open-source solver that can solve the thermal diffusion in a solid.

The tutorial is prepared for OpenFOAM 5.0 from openfoam.org. OpenFOAM v1706 from openfoam.com is also compatible.

[OpenFOAM website](https://openfoam.org/) (variant from The OpenFOAM Foundation)

[OpenFOAM website](https://www.openfoam.com/) (variant from the ESI Group)

## Step 1: Install required software

For simulating the described case, the following software is necessary:

* [OpenFOAM](https://openfoam.org/version/5-0/): the package that provides the fluid and the solid solvers. If you are using Ubuntu, [precompiled packages](https://openfoam.org/download/5-0-ubuntu/) are available.

* [preCICE](https://github.com/precice/precice/wiki/Building): the coupling library.

After installing both OpenFOAM and preCICE, you need to [build the OpenFOAM adapter](https://github.com/precice/openfoam-adapter/wiki/Building).

## Step 2: Setup solvers

Both cases are already configured. If you want to learn more about the configuration, you may read the following pages:

* [OpenFOAM setup (fluid)](https://github.com/precice/openfoam-adapter/wiki/OpenFOAM-setup-(fluid))
* [OpenFOAM setup (solid)](https://github.com/precice/openfoam-adapter/wiki/OpenFOAM-setup-(solid))

Both participants require the `precice-config.xml` file. Since we provide both a serial and a parallel version of the tutorial, this is a link that points either to [precice-config_serial.xml](https://github.com/precice/openfoam-adapter/blob/master/tutorials/CHT/flow-over-plate/buoyantPimpleFoam-laplacianFoam/precice-config_serial.xml) or to [precice-config_parallel.xml](https://github.com/precice/openfoam-adapter/blob/master/tutorials/CHT/flow-over-plate/buoyantPimpleFoam-laplacianFoam/precice-config_parallel.xml), depending on which script is used to run the case. For more information about this file, see the [preCICE wiki](https://github.com/precice/precice/wiki/Basic-Configuration).

## Step 3: Simulate

[Run the coupled simulation](https://github.com/precice/openfoam-adapter/wiki/Running-the-simulation).

## Step 4: Visualize

After the first results are written (a new time directory will be created), you may [visualize the results](Visualization).

## Disclaimer

This offering is not approved or endorsed by OpenCFD Limited, producer and distributor of the OpenFOAM software via www.openfoam.com, and owner of the OPENFOAM® and OpenCFD® trade marks.

[1] M. Vynnycky, S. Kimura, K. Kanev, and I. Pop. Forced convection heat transfer from
a flat plate: the conjugate problem. International Journal of Heat and Mass Transfer,
41(1):45 – 59, 1998.