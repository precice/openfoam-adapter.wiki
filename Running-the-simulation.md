In order to start the simulation, you may start both solvers normally, in arbitrary order, in their own terminals. A _tiling terminal emulator_ or a _terminal multiplexer_ may be handy in this case.

First of all, you must be in the directory that _contains_ the two cases (`openfoam-adapter/tutorials/CHT/flow-over-plate/buoyantPimpleFoam-laplacianFoam/`). Both cases need to be started from the same directory. Open two different terminals for this.

To prepare and start the Fluid participant, run:
```bash
blockMesh -case Fluid
buoyantPimpleFoam -case Fluid
```
or simply run the script `runFluid`.

To prepare and start the Solid participant, run:
```bash
blockMesh -case Solid
laplacianFoam -case Solid
```
or simply run the script `runSolid`.

Each participant will prepare itself and will pause at the preCICE initialization phase, waiting for the other participant. Then, the simulation will continue. The simulated time is 1s and results are written every 0.2s.

![Start of the simulation](https://github.com/precice/openfoam-adapter/wiki/images/tutorial/run_waiting.png)

After a few seconds/minutes, the simulation will end:

![End of the simulation](https://github.com/precice/openfoam-adapter/wiki/images/tutorial/run_end.png)

## One easy script

Alternatively, you may start everything in one terminal, using the `Allrun` script. This script waits for both participants to exit and stores their output in the log files `Fluid.log` and `Solid.log`. You may inspect these files at runtime in another terminal using e.g. `tail -f Solid.log`.

After have you run the tutorial in serial, you can also try to run it in parallel! The case is already set up and the script `Allrun_parallel` does everything for you. In the parallel case, the configuration file `precice-config_parallel.xml` is used, which incorporates all the changes described in the [preCICE wiki page: Changes for Parallel Solvers](https://github.com/precice/precice/wiki/Changes-for-Parallel-Solvers).

After running the simulation, execute `./Allclean` if you want to clean-up.