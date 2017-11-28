To build the adapter, you need to install a few dependencies and then execute the `Allwmake` script. See and adjust the configuration in the beginning of the script, if needed (particularly the location of yaml-cpp). 

_System paths such as `LD_LIBRARY_PATH`, `LIBRARY_PATH` or `CPLUS_INCLUDE_PATH` are currently **not** searched. ([see issue #1](https://github.com/precice/openfoam-adapter/issues/1))_

1. [Download](https://github.com/precice/openfoam-adapter/archive/master.zip) the adapter _or_ (better) install [git](https://git-scm.com/) and clone this repository: `git clone https://github.com/precice/openfoam-adapter.git`.  
2. Install the [yaml-cpp](https://github.com/jbeder/yaml-cpp) headers and shared library, preferably from your Linux distribution's repository.
    * If you are using Ubuntu, you are looking for the package `libyaml-cpp-dev`.
    * If you want to build yaml-cpp from source, you need to build it as a _shared_ library.
    * In both cases, you need to set its paths in `Allwmake`.
3. Install the [preCICE](http://www.precice.org/) headers and library, following its [building instructions](https://github.com/precice/precice/wiki/Building).
    * If you want to use preCICE as a static library, remember to setup its dependencies and their paths in `Allwmake`. You need to set the path to Boost and PETSc (if needed) and uncomment the `ADAPTER_PRECICE_DEP="..."` line.
4. Install an OpenFOAM distribution. Read more in [Notes on OpenFOAM](Notes-on-OpenFOAM).
5. Adjust and then execute the build script: `./Allwmake`.
    * If everything goes well, you will receive a success message.
    * If you receive a message that there were undefined symbols, this probably means that you used preCICE as a static library, but you didn't specify its dependencies correctly.

The `-DADAPTER_DEBUG_MODE` flag inside `ADAPTER_PREP_FLAGS` activates additional debug messages. You may also change the target directory or specify the number of threads to use for the compilation. See the comments in `Allwmake` for more.

In order to upgrade the adapter, or before you build for another OpenFOAM version, run `./Allclean` first. Get the latest version using `git pull`.

Next: [configure and load the adapter](https://github.com/precice/openfoam-adapter/wiki/Configuration) or [run a tutorial](https://github.com/precice/openfoam-adapter/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate).