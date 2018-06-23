# Managing Travis Builds

## Basic Facts
* Travis CI configuration is in file `.travis.yml`, and build scripts are in `bin/build-*linux.sh`. Only Linux builds are currently supported.
* `BUILD_TYPE=Debug` jobs build and install MADNESS+Elemental separately, before building TiledArray' `BUILD_TYPE=Release` jobs build MADNESS+Elemental as a step of the TiledArray build.
* MPICH and (`BUILD_TYPE=Debug` only) MADNESS+Elemental installation directories are _cached_. **Build scripts only verify the presence of installed directories, and do not update them if their configuration (e.g. static vs. shared, or code version) has changed. _Thus it is admin's responsibility to manually wipe out the cache on a per-branch basis_.** It is the easiest to do via the Travis-CI web interface (click on 'More Options' menu at the top right, select 'Caches', etc.).
* Rebuilding cache of prerequisites may take more time than the job limit (50 mins at the moment), so rebuilding cache can take several attempts. Since Travis-CI does not support forced cache updates (see e.g. https://github.com/travis-ci/travis-ci/issues/6410) if the job looks like it's going to time out we report success to Travis just so that it will store cache. __Thus jobs that timed out will be falsely reported as successful (rather than errored)!__ When rebuilding cache it may be necessary to manually restart some build jobs to make sure that cache rebuild is complete (or, just to be sure, restart the whole __build__ one time just to be sure all caches have been rebuilt). Again: this is only relevant when rebuilding caches (i.e. <5% of the time), otherwise there should be no need to restart jobs manually.

# Debugging Travis-CI jobs

## Local debugging
This method requires Docker installed on your local machine. This also assumes that you start at the top of the TiledArray source tree.
1. Create a Travis-CI 'Trusty' docker image: `cd bin; ./docker-travis-build.sh`
2. Run a container using the newly created image: `docker run -it tiledarray-travis-debug bash -l`
3. `cd /home/travis/_build`
4. Configure the job to use the appropriate compiler, compiler version, and debug/release build type:
  * `export BUILD_TYPE=B`, where `B` is `Debug` or `Release`.
  * If want to use GNU C++ compiler (gcc):
    * `export GCC_VERSION=VVV` where `VVV` should be the GCC version to be used. The currently valid values are `5`, `6`, `7`, and `8`.
    * `export CXX=g++`
  * If want to use Clang C++ compiler (clang++):
    * `export GCC_VERSION=7`
    * `export CLANG_VERSION=VVV` where `VVV` should be the Clang version to be used. The currently valid values are `5.0`, `6.0`, and `7`.
    * `export CXX=clang++`
5. Build prerequisites (MPICH, MADNESS+Elemental), TiledArray, and run tests: `./build.sh`

### Notes
* According to [Travis-CI docs](https://docs.travis-ci.com/user/reference/overview/) you want to configure your Docker to run containers with 2 cores and 4 GB of RAM to best match the production environment.
* If you plan to use this container multiple times it might make sense to take a snapshot at this point to avoid having to recompile the prerequisites each and every time. Store it as a separate image, e.g. `docker commit container_id tiledarray-travis-debug:clang-debug`, where `container_id` can be found in the output of `docker ps`. Next time to start debugging you will need to pull updates to the TiledArray source (do `cd /home/travis/build/ValeevGroup/tiledarray && git pull`), then execute step 2 with the new image name, execute step 3, and go directly to step 6.
* To install `gdb` execute `apt-get update && apt-get install gdb`. Also, it appears that to be able to attach `gdb` or any other debugger to a running process you must run the Docker container in privileged mode as `docker run --privileged -it tiledarray-travis-debug:clang-debug bash -l`.
* To debug parallel jobs you want to launch jobs in a gdb in an xterm. To run xterm you need to ssh into the container. To start an ssh server in the container do this:
  * Connect sshd's port of the container (22) to an unprivileged port (say, 2222) of the host: `docker run -p 127.0.0.1:2222:22 --privileged -it tiledarray-travis-debug:clang-debug bash -l`
  * Generate host keys: `ssh-keygen -A`
  * Create a root password: `passwd` and follow prompts. No need to be fancy: security is not a concern here, but `passwd` will not accept an empty password. N.B. This is easier than setting up a pubkey login, so don't bother with that.
  * Edit `/etc/ssh/sshd_config` and allow root to log in by ensuring that `PermitRootLogin` and `PasswordAuthentication` are set to `yes`.
  * Start ssh server: `/etc/init.d/ssh start`
  * You should be able to log in from an xterm on the host side: `ssh -X -p 2222 root@localhost`
