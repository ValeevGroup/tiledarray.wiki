Below is a list of the user definable variables that are used by the TiledArray configure script.

# Modify Configure Script Behavior

|Variables            |Description|
|---------------------|-----------|
|TA_EXPERT            | Enable expert configure mode, which disables automatic installation of missing dependencies. |
|TA_BUILD_UNITTEST    | Set to TRUE to build TiledArray unit tests |
|CMAKE_INSTALL_PREFIX | The installation path for TiledArray |

# Compiler flags
|Variables               | Description                  | Environment variable |
|------------------------|------------------------------|----------------------|
|CMAKE_C_COMPILER        | C compiler                   | CC                   |
|CMAKE_C_FLAGS           | C compile flags              | CFLAGS               |
|CMAKE_CXX_COMPILER      | C++ compiler                 | CXX                  |
|CMAKE_CXX_FLAGS         | C++ compile flags            | CXXFLAGS             |
|CMAKE_Fortran_COMPILER  | Fortran compiler             | F77                  |
|CMAKE_Fortran_FLAGS     | Fortran compile flags        | FFLAGS               |
|CMAKE_CPP_FLAGS         | Compiler Pre-processor flags | CPPFLAGS             |
|CMAKE_EXE_LINKER_FLAGS  | Executable linker flags      | LDFLAGS              |
|CMAKE_BUILD_TYPE        | Build target type: DEBUG, RELEASE, RELWITHDEBINFO, or MINSIZEREL | n/a |

# Modify TiledArray Runtime behavior

| Variables             | Description |
|-----------------------|-------------|
| TA_ERROR              | Set value to define the error handling behavior of TiledArray: throw, assert, or none. The default is throw. |

# Dependency Variables

## MADNESS

| Variables             | Description |
|-----------------------|-------------|
| MADNESS_INCLUDE_DIRS  | Semicolon-separated list of include paths required to use MADNESS |
| MADNESS_COMPILE_FLAGS | Space-separated list of compiler flags required to use MADNESS |
| MADNESS_LIBRARIES     | Semicolon-separated list of libraries required to use MADNESS (full path) |
| MADNESS_LINKER_FLAGS  | Semicolon-separated list of linker flags required to use MADNESS |
| STATIC_LIBRARY_FLAGS  | Extra flags to use when linking static libraries (only used when MADNESS is built as a nested project) |

## MPI

| Variables                | Description |
|--------------------------|-------------|
| MPI_&lt;lang&gt;_COMPILER      | MPI C/C++ compiler wrapper script |
| MPI_&lt;lang&gt;_INCLUDE_PATH  | Comma separated list of include paths required to use MPI |
| MPI_&lt;lang&gt;_COMPILE_FLAGS | Compile flags required to use MPI |
| MPI_&lt;lang&gt;_LIBRARIES     | Comma separated list of libraries required to use MPI |
| MPI_&lt;lang&gt;_LINK_FLAGS    | Link flags required to use MPI |
| DISABLE_MPI              | Set to true to disable MPI |

&lt;lang&gt; may be "C" or "CXX"

## Pthreads

| Variables                | Description |
|--------------------------|-------------|
| CMAKE_THREAD_LIBS_INIT   | Link flag(s) required to use Pthreads |

## LAPACK

| Variables                | Description |
|--------------------------|-------------|
| LAPACK_LIBRARIES         | Comma separated list of libraries required to use LAPACK and BLAS |
| LAPACK_LINKER_FLAGS      | Link flags required to use LAPACK and BLAS |
| INTEGER4                 | If TRUE, set the default Fortran integer size to integer*4 |

## Eigen 3

| Variables                | Description |
|--------------------------|-------------|
| EIGEN_INCLUDE_DIR        | Comma separated list of include directories required to use Eigen 3 |

## Boost

| Variables                | Description |
|--------------------------|-------------|
| BOOST_ROOT               | The root path for Boost (only used when building unit tests) |
| BOOST_INCLUDEDIR         | Comma separated list of include directories required to use Boost (only used when building unit tests) |