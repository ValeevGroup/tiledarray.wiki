# Introduction
TiledArray provides several functions that may be used to initialize array objects. There are two basic methods for initializing arrays: manual and automated construction. When manually constructing an array, users are responsible for calling one of the array constructors and explicitly setting each tile in the array. With this method users are responsible for handling data locality, parallelism, and sparsity. TiledArray also provides automated array factory functions, which handle the complexities of data locality, parallelism, and sparsity. When using an automated factory function users only need to provide the meta data and a tile factory function/functor.

# Array Types
`DistArray` is the distributed-memory array object provided by TiledArray to construct tensor and write algebraic tensor expressions. The class provides two template parameters: a `Tile` type and a `Policy` type.
The tile type specifies the data structure used to represent each sub-block of the array. The default tile type is a double-precision, dense tensor block. The policy type allows users to override the default data structures that the array object uses to represent the array meta data. By default, arrays use the `DensePolicy`; a `SparsePolicy` is also available.
```c++
template <typename Tile = Tensor<double, Eigen::aligned_allocator<double> >,
          typename Policy = DensePolicy>
class DistArray;
```
Though the template interface for `DistArray` is straight forward, it is cumbersome and inconvenient to always specify the tile type (and the policy types for non-dense arrays). Therefore, users are encouraged to use the convenience type definitions and type aliases provided by TiledArray (shown below).
```c++
// Dense Array Typedefs
template <typename T>
using TArray = DistArray<Tensor<T, Eigen::aligned_allocator<T> >, DensePolicy>;
typedef TArray<double>                  TArrayD;
typedef TArray<int>                     TArrayI;
typedef TArray<float>                   TArrayF;
typedef TArray<long>                    TArrayL;
typedef TArray<std::complex<double> >   TArrayZ;
typedef TArray<std::complex<float> >    TArrayC;

// Sparse Array Typedefs
template <typename T>
using TSpArray = DistArray<Tensor<T, Eigen::aligned_allocator<T> >, SparsePolicy>;
typedef TSpArray<double>                TSpArrayD;
typedef TSpArray<int>                   TSpArrayI;
typedef TSpArray<float>                 TSpArrayF;
typedef TSpArray<long>                  TSpArrayL;
typedef TSpArray<std::complex<double> > TSpArrayZ;
typedef TSpArray<std::complex<float> >  TSpArrayC;
```
For example, users may use `TArrayD` or `TArray<double>` to specify a double-precision, dense array. Similarly, the types for double-precision, sparse arrays are `TSpArrayD` and `TSpArray<double>`.

##### Note: `Array` is deprecated
In version 0.4.x and earlier, the array class was named `Array` and required more template parameters (including a dimension template parameter). Unfortunately, this interface proved too be cumbersome and was changed to in version 0.5 to `DistArray` with a reduced set of template parameters (shown above). To maintain backward compatibility, TiledArray provides a template alias that matches the old `Array` interface.
```c++
template <typename T, 
          unsigned int Dimension,
          typename Tile = Tensor<T, Eigen::aligned_allocator<T> >,
          typename Policy = DensePolicy>
using Array = DistArray<Tile, Policy>;
```
This type is deprecated as of version 0.5 and may be removed in a future revision. Users are encouraged to migrate there code to the new array type or type definitions.

# Manual Array Construction
Manual construction of Arrays involves calling one of the array constructors and setting each tile of the array. In general, this is not the preferred method for initializing arrays as the user must consider parallelism when setting tile data. However, it is useful to understand the construction process, and may be necessary for more complex array initialization algorithms in your applications. Users are encouraged to use the automated construction functions in the next section.

## Array Constructors
`DistArray`, the array object provides

#### Default constructor
Constructs an uninitialized array object. Uninitialized arrays contain no tile or meta data. Most of the functions are not available when the array is uninitialized, but these arrays may be assign via a tensor expression assignment or the copy construction.
```c++
DistArray::DistArray();
```

#### Copy constructor
The copy constructor creates a shallow copy of an array. If you need a deep copy of an array, call the `DistArray::clone()` function.
* **other** The array to be copied
```c++
DistArray::DistArray(const DistArray<Tile, Policy>& other);
```

#### Dense array constructor
Constructs an array with the given meta data. This constructor only initializes the array meta data; the array tiles are empty and must be assigned by the user.
* **world** The world where the array will live.
* **trange** The tiled range object that will be used to set the array tiling.
* **pmap** The tile index -> process map
```c++
DistArray::DistArray(World& world, 
                     const trange_type& trange,
                     const std::shared_ptr<pmap_interface>& pmap = 
                         std::shared_ptr<pmap_interface>());
```

#### Sparse array constructor
Constructs an array with the given meta data. This constructor only initializes the array meta data; the array tiles are empty and must be assigned by the user.
* **world** The world where the array will live.
* **trange** The tiled range object that will be used to set the array tiling.
* **shape** The array shape that defines zero and non-zero tiles
* **pmap** The tile-index-to-process map
```c++
DistArray::DistArray(World& world, const trange_type& trange, const shape_type& shape,
    const std::shared_ptr<pmap_interface>& pmap = std::shared_ptr<pmap_interface>());
```

#### Unary mutating constructor
This constructor uses the meta data of `other` to initialize the meta data of the new array. In addition, the tiles of the new array are also initialized using the `op` function/functor, which creates a mutated copy of the tiles in `other`.
* **other** The array to be copied
```c++
template <typename Op>
DistArray::DistArray(const DistArray_& other, Op&& op);
```

## Setting Array Tiles
Once the array is constructed with either the dense or sparse constructor, you must initialize tile data separately. This can be done with any of the array `set()` functions, which will set a tile at a given coordinate or ordinal index. The preferred method for initializing tiles is to define a factory function, functor, or lambda function that can be run in tasks to initialize each tile (see the example application below).

The `set()` function may be called on by any process for any tile. If the tile is not owned by the current process, the tile is sent to and stored on the owning process. It is important to remember that each tile may only be set once. If a tile is set more than once, either on the same process or on two different processes, an error will occur. To avoid this type of error, it is recommended that you construct tiles on the process that owns it. The easiest way to satisfy this requirement is to assign tiles via the array iterator.

**Warning:** When setting tiles it is the user's responsibility to ensure the tile range is correct. There is no check for this type of error due the possibility of delayed assignment of tiles via `Future` objects. However, an error will occur when a tile with an incorrect range is used inside a tensor expression.

#### Tile iterator constructor

Construct a tile at `index`, with the data pointed to by `first`. The size of the data pointed to by `first` is assumed to be at least as large as the volume of the tile being constructed.
* _Index_ The index type (i.e. `index` or `size_type`)
* _InIter_ An input iterator
* **index** The index of the tile to be set
* **first** The iterator that points to the new tile data
```c++
template <typename Index, typename InIter>
void set(const Index& index, InIter first);
```

#### Tile constant value constructor

Construct a tile at `index`, with all elements equal to `value`.
* _Index_ The index type (i.e. `index` or `size_type`)
* **index** The index of the tile to be set
* **value** The constant value to be assigned to all elements of the tile at `index`
```c++
template <typename Index>
void set(const Index& index, const element_type& value = element_type());
```

#### Set tile `index` with future `tile`

This function sets the tile at `index` with the future `tile`. The future may be the result of a task function.
* _Index_ The index type (i.e. `index` or `size_type`)
* **index** The tile index to be set
* **tile** A future to the tile object
```c++
template <typename Index>
void set(const Index& index, const Future<value_type>& tile);
```

#### Set tile `index` to value `tile`

* _Index_ The index type (i.e. `index` or `size_type`)
* **index** The tile index to be set, may be a coordinate or ordinal index
* **tile** The tile object
```c++
template <typename Index>
void set(const Index& index, const value_type& tile);
```

## Example: Dense Array Constructor

The following example constructs a dense array and fills all tiles with `1`. In this application, we show two methods of iterating over local tiles. The first loop, which initializes tiles of array `a`, uses the process map's iterator to construct only the local tiles on each process. The second loop, which initializes tiles of array `b`, also iterates over local tiles, except with the array iterator. Note that the tiles are also constructed in parallel using the world task queue. 

```c++
#include <tiledarray.h>

namespace TA = TiledArray;

// Task function used to initialize tiles
TA::TensorD make_tile(TA::Range& range, const double value) {
  // Construct tile
  TA::TensorD tile(range);

  // Fill the tile with data
  for(int i = 0; i < tile.size(); ++i)
    tile[i] = value;
  return tile;
}

int main(int argc, char** argv) {
  // Initialize the parallel runtime
  TA::World& world = TA::initialize(argc, argv);

  // Construct a 2D tiled range structure that defines
  // the tiling of an array. Each dimension contains
  // 10 tiles.
  TA::TiledRange trange =
      { { 0, 10, 20, 30, 40, 50, 60, 70, 80, 90, 100 },
        { 0, 10, 20, 30, 40, 50, 60, 70, 80, 90, 100 } };

  // Construct a dense arrays
  TA::TArrayD a(world, trange);
  TA::TArrayD b(world, trange);

  // Iterate over local tiles given by the process map iterator
  for(const auto index : * a.get_pmap()) {
    // Spawn tasks to initialize tiles
    TA::Future<TA::TensorD> tile =
        world.taskq.add(& make_tile, a.trange().make_tile_range(index), 1.0);
    // Set the tile at index
    a.set(index, tile);
  }

  // Iterate over local tiles with the array iterator
  for(TA::TArrayD::iterator it = b.begin(); it != b.end(); ++it) {
    // Spawn tasks to initialize tiles and set the result via the iterator
    *it = world.taskq.add(& make_tile, b.trange().make_tile_range(it.ordinal()));
  }

  // Do something useful here ...

  // Tear down the parallel runtime.
  TA::finalize();
  return 0;
}
```

## Example: Sparse Array Constructor

In this example, a sparse array object is constructed. It is similar to the dense constructor example, but here the array constructor requires a `shape` object in addition to the `world` and `trange` objects. Notice that a process map, `pmap`, is needed in this version to avoid recompilation of tile norms on each process. Also, in the first loop, zero tiles must be explicitly skipped when initializing tiles for array `a`. Though this is not necessary for the second loop because array iterators only iterate over local, non-zero tiles.
 
```c++
#include <tiledarray.h>

namespace TA = TiledArray;


// Task function used to initialize tiles
TA::TensorD make_tile(TA::Range& range, const double value) {
  // Construct tile
  TA::TensorD tile(range);

  // Fill the tile with data
  for(int i = 0; i < tile.size(); ++i)
    tile[i] = value;
  return tile;
}

int main(int argc, char** argv) {
  // Initialize the parallel runtime
  TA::World& world = TA::initialize(argc, argv);

  // Construct a 2D tiled range structure that defines
  // the tiling of an array. Each dimension contains
  // 10 tiles.
  TA::TiledRange trange =
      { { 0, 10, 20, 30, 40, 50, 60, 70, 80, 90, 100 },
        { 0, 10, 20, 30, 40, 50, 60, 70, 80, 90, 100 } };

  // Construct a default process map.
  std::shared_ptr<TA::Pmap> pmap =
      TA::SparsePolicy::default_pmap(world, trange.tiles().volume());

  // Use the local tile index iterator provided by pmap to
  // compute tile norms for local tiles
  TA::TensorF tile_norms(trange.tiles(), 0.0f);
  for(const auto index : *pmap) {
    // Make even tiles
    if(index % 2 == 0)
      tile_norms[index] = std::sqrt(trange.make_tile_range(index).volume());
  }

  // Construct the array shape
  TA::TSpArrayD::shape_type shape(world, tile_norms, trange);

  // Construct a dense array
  TA::TSpArrayD a(world, trange, shape, pmap);
  TA::TSpArrayD b(world, trange, shape, pmap);


  // Iterate over local tiles given by the process map iterator
  for(const auto index : * a.get_pmap()) {

    // Skip zero tiles
    if(a.is_zero(index))
      continue;

    // Spawn tasks to initialize tiles
    TA::Future<TA::TensorD> tile =
        world.taskq.add(
            & make_tile, // task function
            a.trange().make_tile_range(index), 1.0); // task arguments

    // Set the tile at index
    a.set(index, tile);
  }

  // Iterate over local, non-zero tiles with the array iterator
  for(TA::TSpArrayD::iterator it = b.begin(); it != b.end(); ++it) {

    // No need to worry about zero tiles when using array iterators.

    // Spawn tasks to initialize tiles
    *it = world.taskq.add(
        & make_tile, // task function
        b.trange().make_tile_range(it.ordinal()), 1.0); // task arguments
  }

  // Do something useful here ...

  // Tear down the parallel runtime.
  TA::finalize();
  return 0;
}
```