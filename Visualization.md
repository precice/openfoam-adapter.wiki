At the end (or after the first write), execute `paraFoam -case Fluid &` to visualize the channel and add the `Solid.foam` file from the ParaView menu. Please note that the extension `.foam` triggeres the internal reader of ParaView and should work in most versions. You may use the reader provided by OpenFOAM if you change the extension to `.FOAM`.

If you want to convert the results to VTK, you may use the command `foamToVTK`, optionally with the `-ascii` flag.

As soon as you load both cases in ParaView, you may use the filter _Group Datasets_ to apply your settings in both domains at the same time.

An example of the visualized expected results can be found in `overview.png`:

[[https://github.com/precice/openfoam-adapter/raw/master/tutorials/CHT/flow-over-plate/buoyantPimpleFoam-laplacianFoam/overview.png|alt=overview]]

Observe that the temperature at the bottom of the plate is 310K and at the inlet 300K. On the interface, the temperature is between these values. An area of higher temperature is formed above the plate, which is shifted towards the front, driven by the flow.

You may use additional filters, such as the _Calculator_ and the _Plot Over Line_, to obtain the distribution of the non-dimensional temperature (T-T_inlet)/(T_solid-T_inlet):

![Plotting the theta on the boundary in ParaView](https://github.com/precice/openfoam-adapter/wiki/images/tutorial/paraview.png)