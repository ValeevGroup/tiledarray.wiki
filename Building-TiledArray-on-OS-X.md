# Software Stack

### Required
* Apple Xcode 3.2 or later
* Cmake 2.8 or later
* Git
* MADNESS
  * Subversion (svn)
  * MPI-2 or MPI-3
  * BLAS (included in OS X Accelerate framework)
* Eigen 3.x or later
* Boost (for unit tests only)

### Recommended
* MacPorts

### Optional
* Doxygen

If you already have all the dependencies installed, you can skip ahead to the Build TiledArray section.

*Note:* Older versions of Xcode included autoconf and automake, but they are very old and do not work correctly with TiledArray.

# Install Dependencies
## Quick Start
This is a guide for the impatient. It provides a brief overview of the steps required to install TiledArray dependencies. You will need to install the following:

1. Xcode from the Mac App Store or [http://developer.apple.com Apple’s Developer website]
2. Command-Line Tools; found in Xcode Preferences or on [http://developer.apple.com Apple’s Developer website]
3. [http://www.macports.org/ MacPorts]
4. Development software with MacPorts via Terminal:

    $ sudo port selfupdate
    $ sudo port install autoconf automake libtool eigen3 boost subversion mercurial doxygen mpich +clang

5. [MADNESS](http://code.google.com/p/m-a-d-n-e-s-s/) ; see [BuildingMadnessonOSX](https://code.google.com/p/m-a-d-n-e-s-s/wiki/BuildingMadnessonOSX) for detailed instructions.

## Installing Xcode
### Lion (10.7) and later
1. Open Mac App Store
2. Search for and “Buy” Xcode (it is free). Xcode will automatically start downloading and install itself.
3. Open Xcode
4. Go to Xcode->Preferences...
5. Select the Downloads and then the components tab
6. Click “Install” next to “Command Line Tools”
7. Check the “Check for and install updates automatically” box

**Note:** Command-line tools are automatically installed with Xcode 4.2.x and earlier.

### Xcode Alternative for Lion (10.7) and later
If you do not want to install Xcode, you may install just Apple's Command-Line Tools package (the same package you would install with Xcode). You can download it from the [Apple Developer website](http://developer.apple.com). The only disadvantage to this method is you must update this software manually.

### Snow Leopard (10.6) and earlier
1. Download Xcode 3.2.6 for Snow Leopard or 3.1.4 for Leopard from [Apple’s Developer website](http://developer.apple.com). You will need to log in with your Apple ID.
2. Open the .dmg file
3. Double click install package
4. Follow the prompts

## MacPorts
MacPorts is a command-line tool that automates the process of downloading, configuring, installing, and updating open-source software in OS X. Most of the software required by TiledArray is available through MacPorts. To install MacPorts:
1. Download the install package from: http://www.macports.org/
2. Open the downloaded .dmg file.
3. Double click the install package
4. Follow the prompts
5. Once MacPorts is installed, in terminal run:

    $ sudo port selfupdate

**Note:** If you are behind a firewall or proxy and having trouble syncing portfiles, you can use the alternate download method described [here](https://trac.macports.org/wiki/howto/PortTreeTarball).

You can install the remaining software need by TiledArray with MacPorts.

    $ sudo port install cmake eigen3 boost subversion git-core doxygen

## Installing MPI
You may choose either MPICH or OpenMPI, both will work equally well on your Mac. You do **NOT** need to install both. To install MPI on your computer you may:
* Use a software management program such as [MacPorts](http://www.macports.org) or [HomeBrew](http://mxcl.github.io/homebrew/).
* Build and install MPI manually. See the documentation for [MPICH](http://www.mpich.org/documentation/guides/) or [OpenMPI](http://www.open-mpi.org/doc/) for details.

### Installing MPICH with MacPorts
If you are using Lion (10.7) or later:
    $ sudo port install mpich +clang
If you are using Snow Leopard (10.6) or earlier:
    $ sudo port install mpich

====Install OpenMPI with MacPorts====
    $ sudo port install openmpi +threads-gcc47


## MADNESS
You have two options for installing MADNESS:
1. Build and install MADNESS as manually as described [here](https://code.google.com/p/m-a-d-n-e-s-s/wiki/BuildingMadnessonOSX).
2. Build and install MADNESS as part of TiledArrayThis is a good option if you only need MADNESS for TiledArray. WIth this option only a subset of MADNESS is built and installed. If you will need MADNESS for other purposes, you should install MADNESS using the standard installation procedure. See the  [BuildingMadnessonOSX] page for build and installation instructions.

# Build TiledArray

## Download
In Terminal:

    $ mkdir tiledarray
    $ cd tiledarray
    $ git clone https://github.com/ValeevGroup/TiledArray.git src

### MADNESS as a Nested Project
If you only need MADNESS for TiledArray, it is recommended that you install MADNESS as a nested project. If you have already installed MADNESS, skip to the Configure TiledArray step.

To build MADNESS as a nested project, you need to copy the MADNESS source into a directory named `madness` in the TiledArray source directory. This can be done in `Terminal` with the following commands:

    $ cd src
    $ svn  checkout  http://m-a-d-n-e-s-s.googlecode.com/svn/local/trunk madness
    $ cd madness
    $ aclocal -I ./config
    $ autoconf
    $ autoheader
    $ automake --add-missing
    $ cd ../..

## Configure
The first step of the configure process is to generate the configure script and Makefile inputs. Run the following commands in from the `tiledarray` directory that you created in the previous step.

    $ cd src
    $ aclocal -I ./config
    $ autoconf
    $ autoheader
    $ automake --add-missing
    $ cd ..
    $ mkdir build
    $ cd build

The configure commands below assume that Eigen 3 and Boost were installed in /opt/local with MacPorts.

### Lion (OS X 10.7) and later

    $ ../src/configure \
        --prefix=/path/to/tiledarray/install \
        --enable-debugging \
        --disable-optimization \
        --enable-error-checking=throw \
        CPPFLAGS="-ansi  -Wvexing-parse -I/opt/local/include -I/opt/local/include/eigen3 -I/path/to/madness/install/include" \
        LIBS="-L/path/to/madness/install/lib" \
        LDFLAGS="-framework Accelerate -Wl,-no_pie"

### Snow Leopard (OS X 10.6) and earlier

    $ ../src/configure \
        --prefix=/path/to/tiledarray/install \
        --enable-debugging \
        --disable-optimization \
        --enable-error-checking=throw \
        CPPFLAGS="-ansi -I/opt/local/include -I/opt/local/include/eigen3 -I/path/to/madness/install/include" \
        LIBS="-L/path/to/madness/install/lib" \
        LDFLAGS="-framework Accelerate"

### Build and Install
    $ make -j
    ... many lines omitted ...
    $ make install

# Information about Compiler
The following compiles have been tested with TiledArray on OS X and are known to work.
* Apple's GCC 4.2.1
* Apple's LLVM GCC 4.2.1
* Apple's Clang 2.0 (svn 2.9) and later -- Preferred
* LLVM Clang 2.9 and later (same as Apple's version)
* Intel 11.x and 12.x
**Note:** Do not use GNU GCC compilers that you build yourself or those provided by MacPorts. They have significant compatibility issues on Macs and may result in strange runtime behavior.