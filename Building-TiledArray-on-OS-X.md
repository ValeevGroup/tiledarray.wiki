# Software Stack

### Required
* Apple Xcode 5 or later
* Cmake 2.8.8 or later
* Git 1.8 or later (included in with Xcode)
* Eigen 3.x or later
* MADNESS
  * autoconf 2.59 or later
  * automake 1.11 or later
  * libtool 2.x or later (??? not sure on earliest working version)
  * MPI-2 or MPI-3
  * LAPACK and BLAS (included in the OS X Accelerate framework)

### Optional
* Doxygen (for documentation only)
* Boost 1.33.0 or later (for unit tests only)

### Recommended
* MacPorts
* Homebrew


If you already have all the dependencies installed, you can skip ahead to the Build TiledArray section.

# Install Dependencies

## Installing Xcode
### OS X 10.9 (Mavericks) and later
1. Open Mac App Store
2. Search for and “Get” Xcode.
3. Open Terminal and enter `xcode-select --install` to install Command Line Tools.


### OS X 10.8 (Mountain Lion) and earlier
Apple only distributes the latest version of Xcode in the Mac App Store. If you have an older version of OS X, you will need to download Xcode from [Apple’s Developer website](http://developer.apple.com). If you are running OS X 10.7 or 10.8, you must also download the Command Line Tools.

## MacPorts and Homebrew
MacPorts and Homebrew are command-line tools that automates the process of downloading, configuring, installing, and updating open-source software in OS X. See the respective websites for download and installation instructions:
* Homebrew http://brew.sh
* MacPorts http://www.macports.org/

### Install dependencies with Homebrew
In terminal run the following commands:

    $ brew update
    $ brew install autoconf automake libtool cmake eigen3 mpich2 --without-fortran
    $ brew install doxygen --with-graphviz --with-libclang boost --c++11 --without-single --without-static

### Install dependencies with MacPorts
**The MPICH port currently does not allow you to build without GCC, which causes runtime issues due to library incompatibilities between the standard C/C++ libraries used by clang and GCC. Also, the OpenMPI port is not built with the correct thread support. Therefore we recommend you use Homebrew instead.**

In terminal run the following commands and enter your password when prompted:

    $ sudo port selfupdate
    $ sudo port install autoconf automake libtool cmake eigen3 +cmake mpich-clang -gcc49
    $ sudo port select --set mpich mpich-clang
    $ sudo port install doxygen boost

**Note:** If you are behind a firewall or proxy and having trouble syncing portfiles, you can use the alternate download method described [here](https://trac.macports.org/wiki/howto/PortTreeTarball).

## MADNESS
You have two options for installing MADNESS:

1. Build and install MADNESS as a nested project. This is the default behavior if MADNESS is not found by the configure script. **RECOMMENDED**
2. Build and install MADNESS manually as described [here](https://github.com/m-a-d-n-e-s-s/madness/wiki/Build-on-OS-X).

# Build TiledArray

## Download
In Terminal:

    $ git clone https://github.com/ValeevGroup/TiledArray.git tiledarray

## Configure

    $ cd tiledarray
    $ mkdir build
    $ cd build
    $ cmake \
        -DCMAKE_INSTALL_PREFIX=/path/to/tiledarray/install \
        -DCMAKE_TOOLCHAIN_FILE=../cmake/toolchains/osx-clang-mpi-accelerate.cmake \
        ..

You can specify additional search paths for dependencies that are installed in non-standard locations by adding a semicolon-separated list paths to the `CMAKE_PREFIX_PATH` variable. For example, 

    $ cmake \
        -DCMAKE_INSTALL_PREFIX=/path/to/tiledarray/install \
        -DCMAKE_TOOLCHAIN_FILE=../cmake/toolchains/osx-clang-mpi-accelerate.cmake \
        -DCMAKE_PREFIX_PATH="/path/to/dependency;/path/to/other/dependency"
        ..

### Build and Install
    $ make -j
    ... many lines omitted ...
    $ make install

# Information about Compiler
The following compiles have been tested with TiledArray on OS X and are known to work.
* Apple's Clang 5 and later **(Preferred)**
* LLVM Clang 3.4 and later (same as Apple's version)
* Intel 14.x and 15.x

**Note:** Do not use GNU GCC compilers that you build yourself nor those provided by MacPorts or Homebrew. They have significant compatibility issues on OS X and may result in strange runtime behavior.