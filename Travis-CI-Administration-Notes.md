# Managing Travis Builds

## Basic Facts
* Travis CI configuration is in file `.travis.yml`, and build scripts are in `bin/build-*linux.sh`. Only Linux builds are currently supported.
* `BUILD_TYPE=Debug` jobs build and install MADNESS+Elemental separately, before building TiledArray' `BUILD_TYPE=Release` jobs build MADNESS+Elemental as a step of the TiledArray build.
* MPICH and (`BUILD_TYPE=Debug` only) MADNESS+Elemental installation directories are _cached_. **Build scripts only verify the presence of installed directories, and do not update them if their configuration (e.g. static vs. shared, or code version) has changed. _Thus it is admin's responsibility to manually wipe out the cache on a per-branch basis_.** It is the easiest to do via the Travis-CI web interface (click on 'More Options' menu at the top right, select 'Caches', etc.).

## Debugging Travis-CI jobs
notes to be added ...
