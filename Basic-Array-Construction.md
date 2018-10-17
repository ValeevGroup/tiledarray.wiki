# Introduction
TiledArray provides several functions that may be used to initialize array objects. There are two basic methods for initializing arrays: manual and automated construction. When manually constructing an array, users are responsible for calling one of the array constructors and explicitly setting each tile in the array. With this method users are responsible for handling data locality, parallelism, and sparsity. TiledArray also provides automated array factory functions, which handle the complexities of data locality, parallelism, and sparsity. When using an automated factory function users only need to provide the meta data and a tile factory function/functor.

# Array Types
`DistArray` is the distributed-memory array object provided by TiledArray to construct tensor and write algebraic tensor expressions. The class provides two template parameters: a `Tile` type and a `Policy` type.
The tile type specifies the data structure used to represent each sub-block of the array. The default tile type, `Tensor<double>`, is a double-precision, dense tensor block. The policy type allows users to override the default data structures that the array object uses to represent the array meta data. By default, arrays use the `DensePolicy`; a `SparsePolicy` is also available.
```c++
template <typename Tile = Tensor<double, Eigen::aligned_allocator<double> >,
          typename Policy = DensePolicy>
class DistArray;
```
Though the template interface for `DistArray` is straightforward, it is cumbersome and inconvenient to always specify the tile type (and the policy types for non-dense arrays). Therefore, users are encouraged to use the convenience type definitions and type aliases provided by TiledArray (shown below).
```c++
namespace TiledArray {

// Dense Array Typedefs
template <typename T>
using TArray = DistArray<Tensor<T, Eigen::aligned_allocator<T> >, DensePolicy>;
typedef TArray<double>                  TArrayD;
typedef TArray<float>                   TArrayF;
typedef TArray<std::complex<double> >   TArrayZ;
typedef TArray<std::complex<float> >    TArrayC;
typedef TArray<long>                    TArrayL;
typedef TArray<int>                     TArrayI;

// Sparse Array Typedefs
template <typename T>
using TSpArray = DistArray<Tensor<T, Eigen::aligned_allocator<T> >, SparsePolicy>;
typedef TSpArray<double>                TSpArrayD;
typedef TSpArray<float>                 TSpArrayF;
typedef TSpArray<std::complex<double> > TSpArrayZ;
typedef TSpArray<std::complex<float> >  TSpArrayC;
typedef TSpArray<long>                  TSpArrayL;
typedef TSpArray<int>                   TSpArrayI;

}
```
For example, users may use `TArrayD` or `TArray<double>` to specify a double-precision, dense array. Similarly, the types for double-precision, sparse arrays are `TSpArrayD` and `TSpArray<double>`.

##### Note: `Array` is deprecated
In version 0.4.x and earlier, the array class was named `Array` and required more template parameters (including a dimension template parameter). Unfortunately, the interface design with the array type parametrized by the number of dimensions proved too be cumbersome and was changed to in version 0.5 to `DistArray` with a reduced set of template parameters (shown above). To maintain backward compatibility, TiledArray provides a template alias that matches the old `Array` interface.
```c++
namespace TiledArray {

template <typename T, 
          unsigned int Dimension,
          typename Tile = Tensor<T, Eigen::aligned_allocator<T> >,
          typename Policy = DensePolicy>
using Array = DistArray<Tile, Policy>;

}
```
This type is deprecated as of version 0.5 and may be removed in a future revision. Users are encouraged to migrate their code to use the ```DistArray``` class, or its ```TArray``` and ```TSpArray``` aliases, directly.

# Manual Array Construction
Manual construction of Arrays involves calling one of the array constructors and setting each tile of the array. In general, this is not the preferred method for initializing arrays as the user must consider parallelism when setting tile data. However, it is useful to understand the construction process, and may be necessary for more complex array initialization algorithms in your applications. Users are encouraged to use the automated construction functions in the next section.

## Array Constructors

#### Default constructor
Constructs an uninitialized array object. Uninitialized arrays contain no tile or meta data. Most of the functions are not available when the array is uninitialized, but these arrays may be assigned via a tensor expression assignment or the copy construction.
```c++
DistArray::DistArray();
```

#### Copy constructor
The copy constructor creates a shallow copy of an array. If you need a deep copy of an array, call the `DistArray::clone()` function.
* **other** The array to be copied
```c++
DistArray::DistArray(const DistArray& other);
```

#### Array Constructor
Constructs an array with the given meta data. This constructor only initializes the array meta data; array tiles are empty and must be explicitly assigned by the user.
* `world` The world where the array will live.
* `trange` The tiled range object that will be used to set the array tiling.
* `shape` The array shape that defines zero and non-zero tiles (**sparse array only**)
* `pmap` The tile-index-to-process map
```c++
DistArray::DistArray(World& world, 
                     const trange_type& trange,
                     const std::shared_ptr<pmap_interface>& pmap = 
                         std::shared_ptr<pmap_interface>());

DistArray::DistArray(World& world, 
                     const trange_type& trange,
                     const shape_type& shape,
                     const std::shared_ptr<pmap_interface>& pmap = 
                         std::shared_ptr<pmap_interface>());
```

#### Unary transform constructor
This constructor uses the meta data of `other` to initialize the meta data of the new array. In addition, the tiles of the new array are also initialized using the `op` function/functor, which creates a transformed copy of the tiles in `other`. This ctor can also be used for tile type conversion.
* `other` The array to be copied; must have same policy type `Policy` as that of the array being constructed, but can have a different tile type `ArgTile`.
* `op` A function/functor that transforms the tiles of other; the following must be a valid expression `op(Tile& out_file, const ArgTile& in_tile)`, where `Tile` is the tile type of the array being constructed.
```c++
template <typename ArgTile, typename Op>
DistArray::DistArray(const DistArray<ArgTile,Policy>& other, Op&& op);
```

## Setting Array Tiles
Once the array is constructed with either the dense or sparse constructor, you must initialize tile data separately. This can be done with any of the array `set()` functions, which will set a tile at a given coordinate or ordinal index. The preferred method for initializing tiles is to define a factory function, functor, or lambda function that can be run in tasks to initialize each tile (see the example application below).

The `set()` function may be called on by any process for any tile. If the tile is not owned by the current process, the tile is sent to and stored on the owning process. It is important to remember that each tile may only be set once. If a tile is set more than once, either on the same process or on two different processes, an error will occur. To avoid this type of error, it is recommended that you construct tiles on the process that owns it. The easiest way to satisfy this requirement is to assign tiles via the array iterator.

**Warning:** When setting tiles it is the user's responsibility to ensure the tile range is correct. There is no check for this type of error due the possibility of delayed assignment of tiles via `Future` objects. However, an error will occur when a tile with an incorrect range is used inside a tensor expression.

#### Tile iterator constructor

Construct a tile at `index`, with the data pointed to by `first`. The size of the data pointed to by `first` is assumed to be at least as large as the volume of the tile being constructed.
* `index` The index of the tile to be set
* `first` The iterator that points to the new tile data
```c++
template <typename Index, typename InIter>
void DistArray::set(const Index& index, InIter first);
```

#### Tile constant value constructor

Construct a tile at `index`, with all elements equal to `value`.
* `index` The tile index to be set, may be a coordinate or ordinal index
* `value` The constant value to be assigned to all elements of the tile at `index`
```c++
template <typename Index>
void DistArray::set(const Index& index, const element_type& value = element_type());
```

#### Set tile `index` with future `tile`

This function sets the tile at `index` with the future `tile`. The future may be the result of a task function.
* `index` The tile index to be set, may be a coordinate or ordinal index
* `tile` A future to the tile object
```c++
template <typename Index>
void DistArray::set(const Index& index, const Future<value_type>& tile);
```

#### Set tile `index` to value `tile`

* `index` The tile index to be set, may be a coordinate or ordinal index
* `tile` The tile object
```c++
template <typename Index>
void DistArray::set(const Index& index, const value_type& tile);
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

  // Fill the tile with value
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

  // Fill the tile with value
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

# Automatic Array Construction

As you can see from the above example applications, constructing array objects involves some consideration when initializing arrays in distributed-memory environments. In addition, constructing sparse arrays can be difficult as it presents a chicken-and-egg problem, where the tiles are needed to compute the norms for the shape, but the shape is needed to construct the array which holds the tiles. To simplify the process of constructing array objects, TiledArray provides several functions that automate the parallel initialization array objects.

## Array Factory Functions

These functions are used to construct `DistArray` objects. Users must provide a world object, tiled range object, a process map (optional), and function/functor that generates the tiles for the new array object.
* `world` The world where the array will live
* `trange` The tiled range of the array
* `pmap` A shared pointer to the array process map (optional)
* `op` The tile function/functor
```c++
namespace TiledArray {

template <typename Array, typename Op>
inline Array
make_array(TiledArray::World& world, const TiledArray::TiledRange& trange, Op&& op);

template <typename Array, typename Op>
inline Array
make_array(TiledArray::World& world, const TiledArray::& trange,
    const std::shared_ptr<TiledArray::Pmap>& pmap, Op&& op);

}
```

The expected signature of the tile operation is:
```c++
float op(TiledArray::TensorD& tile, const TiledArray::Range& range);
```
where the return value of `op` is the 2-norm (Frobenius norm) of the result tile and `tile_t` is the tile type of the `arg` array.

#### Example
If you want to create an array with were the elements are equal to `1`, the function call may look like:
```c++
auto array =
    TiledArray::make_array<TiledArray::TArrayD>(world, trange,
          [=] (TiledArray::TensorD& tile, const TiledArray::Range& range) -> float {
            tile = TiledArray::Tensor<double>(range);
            for(auto& it : tile)
              it = 1;
            return tile.norm();
          });
```
Note that the `tile` passed to the factory function in the above example is default constructed (contains no data) and must be initialized inside the function with the provided range object. If array is sparse and the tile should be zero, the tile factory function may return `0.0f` and `tile` may be empty when it returns.

## Mutating Array Factory Functions

Array objects may also be constructed from other arrays. The `TiledArray::foreach()` function applies a mutating function to each tile of an array object, and stores the result in a new array object. Users must provide a
function/functor that initializes the tiles for the new  `DisArray` object. 

* `arg` The input array argument
* `op` The tile factory function

```c++
namespace TiledArray {

template <typename Tile, typename Op>
inline DistArray<Tile, DensePolicy>
foreach(const DistArray<Tile, DensePolicy>& arg, Op&& op);

template <typename Tile, typename Op>
inline DistArray<Tile, SparsePolicy>
foreach(const DistArray<Tile, SparsePolicy> arg, Op&& op);

}
```

The expected signature of the tile operation is:

```c++
float op(tile_t& result_tile, const tile_t& arg_tile);
```
where the return value of `op` is the 2-norm (Frobenius norm) of the result tile and `tile_t` is the tile type of the `arg` array.

#### Example
If we want to create a new array with were each element is equal to the square root of the corresponding element of the original
array:
```c++
TiledArray::TArrayD out_array =
    TiledArray::foreach(in_array, [] (TiledArray::TensorD& out_tile,
                          const TiledArray::TensorD& in_tile) -> float
                      {
                        out_tile = in_tile.unary([&] (const double value) -> double {
                          return std::sqrt(value);
                        });
                        return out_tile.norm();
                      });
```

## Expression Construction

Default constructed array may also be initialized via a tensor expression assignment. For example,
```c++
TiledArray::TArrayD c;
c("i,j") = a("i,k") * b("k,j");
```
