# Table of content

* [User Defined Tile Operations](#wiki-user-defined-tile-operations)
  * [Tile Operations](#wiki-tile-operations)
    * [Unary Tile Operations](#wiki-unary-tile-operations)
    * [Binary Tile Operations](#wiki-binary-tile-operations)
  * [Constructing Expressions](#wiki-constructing-expressions)
* [User Defined Tiles](#wiki-user-defined-tiles)
  * [Lazy Tiles](#wiki-lazy-tiles)
  * [Data Tiles](#wiki-data-tiles)
* [User Defined Shapes](#wiki-ser-defined-shapes)
* [User Defined Process Map](#wiki-user-defined-process-map)

# User Defined Tile Operations

TiledArray allows users to easily compose efficient tile operations. To do this, users must:

1. Define a tile operation
2. Construct an expression

## Tile Operations 

Tile operations handle a number of different use cases. For example, they must apply arithmetic operations to input tiles, evaluate lazy tiles, select optimized evaluation kernels based on the input to the expressions, etc. Given the number of variations in the input, implementation of tile operations can be very complex. To simplify the process of creating tile operations, TiledArray provides two base classes that can be used to implement custom tile operations.

The following tile operation classes show the basic implementation for tile operations. You should add any additional constructors or member functions necessary to implement your expression.

### Unary Tile Operations

Below is the minimum interface required to implement a unary tile operation. The `permute()` and `no_permute()` functions is where you will implement your the tile evaluation algorithm.

* `permute(const Arg& arg) const` --- Construct a new tile base on `arg` and apply a permutation to the result.
* `no_permute(const Arg& arg) const` --- Construct a new tile base on `arg`.
* `no_permute(Arg& arg) const` --- Modify `arg`.

In addition, the template arguments of your tile operation must match that of `UnaryTileOp`.

```c++
template <typename Result, typename Arg, bool Consumable>
class UnaryTileOp : public TiledArray::UnaryInterface<UnaryTileOp<Result, Arg, Consumable> >
{
public:
  typedef UnaryTileOp<Result, Arg, Consumable> UnaryTileOp_;                        // This object type
  typedef UnaryInterface<UnaryTileOp_> UnaryInterface_;                             // Base class type
  typedef typename UnaryInterface_::argument_type argument_type;                    // The argument type
  typedef typename UnaryInterface_::result_type result_type;                        // The result tile type
  typedef typename TiledArray::detail::scalar_type<result_type>::type scalar_type;  // Scalar type

protected:
  using UnaryInterface_::perm_; // The result permutation

public:

  /// Default constructor
  UnaryTileOp();

  /// Copy constructor
  UnaryTileOp(const UnaryTileOp_& other);

  /// Assignment operator
  UnaryTileOp_& operator=(const UnaryTileOp_& other);

  // Import interface from UnaryInterface
  using UnaryInterface_::operator();

  // Implement permuting tile evaluation
  result_type permute(const Arg& arg) const;

  // Implement non-permuting, non-consuming tile evaluation
  template <bool C>
  typename madness::enable_if_c<!C, result_type>::type
  no_permute(const Arg& arg) const;

  // Implement non-permuting, consuming tile evaluation
  template <bool C>
  typename madness::enable_if_c<C, result_type>::type
  no_permute(Arg& arg) const;

}; // class UnaryTileOp
```

### Binary Tile Operations

Below is the minimum interface required to implement a binary tile operation. The `permute()` and `no_permute()` functions is where you will implement your the tile evaluation algorithm.

* `permute(const Left& left, const Right& right) const` --- Apply the binary operation to `left` and `right`, and permute the result.
* `permute(zero_left_type, const Right& right) const` --- Apply the binary operation to `right`, with an implicit zero tile for `left`, and permute the result.
* `permute(const Left& left, zero_right_type) const` --- Apply the binary operation to `left`, with an implicit zero tile for `right`, and permute the result.
* `no_permute(const Left& left, const Right& right) const` --- Apply the binary operation to `left` and `right` to produce a new tile.
* `no_permute(zero_left_type, const Right& right) const` --- Apply the binary operation to `right`, with an implicit zero tile for `left`, to produce a new tile.
* `no_permute(const Left& left, zero_right_type) const` --- Apply the binary operation to `left`, with an implicit zero tile for `right`, to produce a new tile.
* `no_permute(Left& left, const Right& right)` --- Apply the binary operation to `left` and `right` and store the result in `left`.
* `no_permute(Left& left, zero_right_type) const` --- Apply the binary operation to `left`, with an implicit zero tile for `right`, and store the result in `left`.
* `no_permute(const Left& left, Right& right) const` --- Apply the binary operation to `left` and `right`, and store the result in `right`.
* `no_permute(zero_left_type, Right& right) const` --- Apply the binary operation to `right`, with an implicit zero tile for `left`, and store the result in `right`.

In addition, the template arguments of your tile operation must match that of `BinaryTileOp`.

```c++
template <typename Result, typename Left, typename Right, bool LeftConsumable, bool RightConsumable>
class BinaryTileOp : public TiledArray::BinaryInterface<BinaryTileOp<Result, Left, Right, LeftConsumable, RightConsumable> >
{
public:
  typedef BinaryTileOp<Result, Left, Right, LeftConsumable, RightConsumable> BinaryTileOp_; // This object type
  typedef BinaryInterface<BinaryTileOp_> BinaryInterface_;                                  // Interface base class type
  typedef typename BinaryInterface_::first_argument_type first_argument_type;               // The left-hand argument type
  typedef typename BinaryInterface_::second_argument_type second_argument_type;             // The right-hand argument type
  typedef typename BinaryInterface_::zero_left_type zero_left_type;                         // Zero left-hand tile type
  typedef typename BinaryInterface_::zero_right_type zero_right_type;                       // Zero right-hand tile type
  typedef typename BinaryInterface_::result_type result_type;                               // The result tile type

protected:
  using BinaryInterface_::perm_; // The result permutation

public:

  // Default constructor
  BinaryTileOp();

  // Copy constructor
  BinaryTileOp(const BinaryTileOp_& other);

  // Copy assignment
  BinaryTileOp_& operator=(const BinaryTileOp_& other);

  // Import interface from base class
  using BinaryInterface_::operator();

  // Implement permuting tile evaluation

  result_type permute(const Left& first, const Right& second) const;

  result_type permute(zero_left_type, const Right& second) const;

  result_type permute(const Left& first, zero_right_type) const;

  // Implement non-permuting, non-consuming tile evaluation

  template <bool LC, bool RC>
  typename madness::enable_if_c<!(LC || RC), result_type>::type
  no_permute(const Left& left, const Right& right) const;

  template <bool LC, bool RC>
  typename madness::enable_if_c<!RC, result_type>::type
  no_permute(zero_left_type, const Right& right) const;

  template <bool LC, bool RC>
  typename madness::enable_if_c<!LC, result_type>::type
  no_permute(const Left& left, zero_right_type) const;


  // Implement non-permuting, consuming tile evaluation

  template <bool LC, bool RC>
  typename madness::enable_if_c<LC, result_type>::type
  no_permute(Left& left, const Right& right) const;

  template <bool LC, bool RC>
  typename madness::enable_if_c<LC, result_type>::type
  no_permute(Left& left, zero_right_type) const;

  template <bool LC, bool RC>
  typename madness::enable_if_c<!LC && RC, result_type>::type
  no_permute(const Left& left, Right& right) const;

  template <bool LC, bool RC>
  typename madness::enable_if_c<RC, result_type>::type
  no_permute(zero_left_type, Right& right) const;

}; // class BinaryTileOp
```

## Constructing Expressions

After you have created your custom tile operation, you need to construct an expression object. TiledArray provides two helper classes that you can use to construct an expression object. Two simple example of expression factory functions are given below.

**Note:** If you wish to use overloaded the arithmetic operators for your expression factories, they must be in the `TiledArray::expressions` namespace.

##### Unary expression function

```c++
template <typename Arg>
typename TiledArray::UnaryExpr<Arg, UnaryTileOp>::type
my_unary_function(const Arg& arg) {
  typename TiledArray::UnaryExpr<Arg, UnaryTileOp>::op_type op;
  return TiledArray::UnaryExpr<Arg, UnaryTileOp>::make(arg, op);
}
```

##### Binary Expression Function

```c++
template <typename Left, typename Right>
typename TiledArray::BinaryExp<Left, Right, BinaryTileOp>::type
my_binary_function(const Left& left, const Right& right) {
  typename TiledArray::BinaryExpr<Left, Right, BinaryTileOp>::op_type op;
  return TiledArray::BinaryExpr<Left, Right, BinaryTileOp>::make(left, right, op);
}
```

# User Defined Tiles

TiledArray supports two types of tiles: data tiles and lazy evaluation tiles. Data tiles are used as the input and output to arithmetic operations such as addition or multiplication. Lazy tiles are used to generate data tiles. The default data tile provided TiledArray is `TiledArray::Tensor`.

## Lazy Tiles

Lazy tiles are used to by TiledArray to generated data tiles that are then fed into arithmetic operations. Data tiles are generated only when they are needed and discarded immediately after use. Common uses for lazy tiles include generating tiles data via an algorithm or reading data from disk.

The main requirements of lazy tiles are:

1. `tyepdef ... eval_type`, which is the data tile type (e.g. TiledArray::Tensor).
2. `eval_type` cannot be the same object type as the lazy tile itself.
3. `operator eval_type() const`, which is the function used to generate the data tile.

Lazy tiles should have the following interface.

```c++
class MyLazyTile {
public:
  typedef ... eval_type; // The evaluation type for this tile

  // Default constructor
  MyLazyTile();

  // Copy constructor
  MyLazyTile(const MyLazyTile& other);

  // Assignment operator
  MyLazyTile& operator=(const MyLazyTile& other);

  // Convert lazy tile to data tile
  operator eval_type() const;

  // MADNESS compliant serialization
  template <typename Archive>
  void serialize(const Archive&);

}; // class MyLazyTile
```

## Data Tiles

TiledArray supports user defined tile types. User defined tiles must match the interface of TiledArray Tensor in order to be compatible with existing infrastructure. TiledArray assumes that copies of tiles are shallow copies, and deep copies are performed by `clone()`.

Below is the minimum interface custom tiles required by TiledArray.

```c++
namespace MyNamespace {

  class MyTile {
  public:
    // Typedefs
    typedef MyTile eval_type;             // The type used when evaluating expressions
    typedef TiledArray::Range range_type; // Tensor range type
    typedef ... value_type;               // Element type
    typedef ... numeric_type;             // The scalar type that is compatible with value_type
    typedef ... size_type;                // Size type

  public:

    // Default constructors (may be uninitialized)
    MyTile();

    /// Shallow copy constructor
    MyTile(const MyTile& other);

    // Shallow ssignment operator
    MyTile& operator=(const MyTile& other);

    // Deep copy
    MyTile clone() const;

    // Tile range accessor
    const range_type& range() const;

    // Number of elements in the tile
    size_type size() const;

    // Initialization check. True if the tile is fully initialized.
    bool empty() const;

    // MADNESS compliant serialization
    template <typename Archive>
    void serialize(Archive& ar);

  }; // class MyTile

  // Permutation operation

  // result[perm ^ i] = arg[i]
  MyTile permute(const MyTile& arg, const TiledArray::Permutation& perm);

  // Scaling operations

  // result[i] = arg[i] * factor
  MyTile scale(const MyTile& arg, const MyTile::numeric_type factor);
  // result[perm ^ i] = arg[i] * factor
  MyTile scale(const MyTile& arg, const MyTile::numeric_type factor, const TiledArray::Permutation& perm);
  // arg[i] *= factor
  MyTile& scale_to(MyTile& arg, const MyTile::numeric_type factor);

  // Addition operations

  // result[i] = left[i] + right[i]
  MyTile add(const MyTile& left, const MyTile& right);
  // result[i] = (left[i] + right[i]) * factor
  MyTile add(const MyTile& left, const MyTile& right, const MyTile::numeric_type factor);
  // result[i] = arg[i] + value
  MyTile add(const MyTile& arg, const MyTile::value_type& value);

  // result[perm ^ i] = left[i] + right[i]
  MyTile add(const MyTile& left, const MyTile& right, const TiledArray::Permutation& perm);
  // result[perm ^ i] = (left[i] + right[i]) * factor
  MyTile add(const MyTile& left, const MyTile& right, const MyTile::numeric_type factor, const TiledArray::Permutation& perm);
  // result[perm ^ i] = arg[i] + value
  MyTile add(const MyTile::value_type& value, const TiledArray::Permutation& perm);

  // left[i] += right[i]
  MyTile& add_to(MyTile& left, const MyTile& right);
  // (left[i] += right[i]) *= factor
  MyTile& add_to(MyTile& left, const MyTile& right, const MyTile::numeric_type factor);
  // arg[i] += value
  MyTile& add_to(MyTile& arg, const MyTile::value_type& value);

  // Subtraction operations

  // result[i] = left[i] - right[i]
  MyTile subt(const MyTile& left, const MyTile& right);
  // result[i] = (left[i] - right[i]) * factor
  MyTile subt(const MyTile& left, const MyTile& right, const MyTile::numeric_type factor);
  // result[i] = arg[i] - value
  MyTile subt(const MyTile& arg, const MyTile::value_type& value);

  // result[perm ^ i] = left[i] - right[i]
  MyTile subt(const MyTile& left, const MyTile& right, const TiledArray::Permutation& perm);
  // result[perm ^ i] = (left[i] - right[i]) * factor
  MyTile subt(const MyTile& left, const MyTile& right, const MyTile::numeric_type factor, const TiledArray::Permutation& perm);
  // result[perm ^ i] = arg[i] - value
  MyTile subt(const MyTile::value_type value, const TiledArray::Permutation& perm);

  // left[i] -= right[i]
  MyTile& subt_to(MyTile& left, const MyTile& right);
  // (left[i] -= right[i]) *= factor
  MyTile& subt_to(MyTile& left, const MyTile& right, const MyTile::numeric_type factor);
  // arg[i] -= value
  MyTile& subt_to(const MyTile::value_type& value);

  // Multiplication operations

  // result[i] = left[i] * right[i]
  MyTile mult(const MyTile& left, const MyTile& right);
  // result[i] = (left[i] * right[i]) * factor
  MyTile mult(const MyTile& left, const MyTile& right, const MyTile::numeric_type factor);

  // result[perm ^ i] = left[i] * right[i]
  MyTile mult(const MyTile& left, const MyTile& right, const TiledArray::Permutation& perm);
  // result[perm^ i] = (left[i] * right[i]) * factor
  MyTile mult(const MyTile& left, const MyTile& right, const MyTile::numeric_type factor, const TiledArray::Permutation& perm);

  // left[i] *= right[i]
  MyTile& mult_to(MyTile& left, const MyTile& right);
  // (left[i] *= right[i]) *= factor
  MyTile& mult_to(MyTile& left, const MyTile& right, const MyTile::numeric_type factor);

  // Negation operations

  // result[i] = -arg[i]
  MyTile neg(const MyTile& arg);
  // result[perm ^ i] = -arg[i]
  MyTile neg(const MyTile& arg, const TiledArray::Permutation& perm);
  // arg[i] = -arg[i]
  MyTile& neg_to(MyTile& arg);

  // Contraction operations

  // _GEMM operation with fused indices as defined by gemm_helper
  MyTile gemm(const MyTile& left, const MyTile& right, const MyTile::numeric_type factor,
      const TiledArray::math::GemmHelper& gemm_helper);

  // Reduction operations

  // Sum of hyper diagonal elements
  MyTile::numeric_type trace(const MyTile& arg);
  // foreach(i) result += arg[i]
  MyTile::numeric_type sum(const MyTile& arg);
  // foreach(i) result *= arg[i]
  MyTile::numeric_type prod(const MyTile& arg);
  // foreach(i) result += arg[i] * arg[i]
  MyTile::numeric_type norm_sqared(const MyTile& arg);
  // sqrt(norm_squared(arg))
  MyTile::numeric_type norm(const MyTile& arg);
  // foreach(i) result = max(result, arg[i])
  MyTile::numeric_type max(const MyTile& arg);
  // foreach(i) result = min(result, arg[i])
  MyTile::numeric_type min(const MyTile& arg);
  // foreach(i) result = max(result, abs(arg[i]))
  MyTile::numeric_type abs_max(const MyTile& arg);
  // foreach(i) result = max(result, abs(arg[i]))
  MyTile::numeric_type abs_min(const MyTile& arg);
  // foreach(i) result += left[i] * right[i]
  MyTile::numeric_type norm_sqared(const MyTile& left, const MyTile& right);
  
} // MyNamespace
```

# User Defined Shapes

You can define a shape object for your `Array` object, which defines the sparsity of an array. A shape object is a replicated object, so you should design your shape object accordingly. You may implement an initialization algorithm for your shape that communicates with other processes. However, communication is not allowed after the object has been initialized, shape arithmetic operations must be completely local (non-communicating) operations. 

```c++
class MyShape {
public:

  // Return true if range matches the range of this shape
  bool validate(const Range& shape);

  // Returns true if the 
  template <typename Index>
  bool is_zero(const Index&);

  /// Returns true if this shape is dense.
  bool is_dense();
}; // class MyShape

// Permute shape
MyShape perm(const MyShape& arg, const Permutation& perm);

// Scale shape
template <typename Scalar>
MyShape scale(const MyShape& arg, const Scalar factor);

// Scale and permute shape
template <typename Scalar>
MyShape scale(const MyShape& arg, const Scalar factor, const Permutation& perm);

// Add shapes
MyShape add(const MyShape& left, const MyShape& right);

// Add shapes and permute the result
MyShape add(const MyShape& left, const MyShape& right, const Permutation& perm);

// Add and scale shapes
template <typename Scalar>
MyShape add(const MyShape& left, const MyShape& right, const Scalar factor);

// Add and scale shapes, and permute the result
template <typename Scalar>
MyShape add(const MyShape& left, const MyShape& right, const Scalar factor, const Permutation& perm);

// Add a constant to a shape
template <typename Scalar>
MyShape add(const MyShape& arg, const Scalar value)

// Add a constant to and scale a shape, and permute the result
template <typename Scalar>
MyShape add(const MyShape& arg, const Scalar value, const Permutation& perm);

// Subtract shapes
MyShape subt(const MyShape& left, const MyShape& right);

// Subtract shapes, and permute the result
MyShape subt(const MyShape& left, const MyShape& right, const Permutation& perm);

// Subtract and scale shapes 
template <typename Scalar>
MyShape subt(const MyShape& left, const MyShape& right, const Scalar factor);

// Subtract and scale shapes, and permute the result
template <typename Scalar>
MyShape subt(const MyShape& left, const MyShape& right, const Scalar factor, const Permutation& perm);

// Subtract a constant value
template <typename Scalar>
MyShape subt(const MyShape& arg, const Scalar value);

// Subtract a constant value, and permute the result
template <typename Scalar>
MyShape subt(const MyShape& arg, const Scalar value, const Permutation& perm);

// Multiply shapes
MyShape mult(const MyShape& left, const MyShape& right);

// Multiply shapes, and permute the result
MyShape mult(const MyShape& left, const MyShape& right, const Permutation& perm);

// Multiply and scale shapes
template <typename Scalar>
MyShape mult(const MyShape& left, const MyShape& right, const Scalar factor);

// Multiply and scale shapes, and permute the result
template <typename Scalar>
MyShape mult(const MyShape& left, const MyShape& right, const Scalar factor, const Permutation& perm);

// Contract and scale shapes
template <typename Scalar>
MyShape gemm(const MyShape& left, const MyShape& right, const Scalar factor,
    const TiledArray::math::GemmHelper& gemm_helper);

// Contract and scale shapes, and permute the result
template <typename Scalar>
MyShape gemm(const MyShape& left, const MyShape& right, const Scalar factor, 
    const TiledArray::math::GemmHelper& gemm_helper, const TiledArray::Permutation& perm);

```

# User Defined Process Map

You can also create process maps for your `Array` object, which is used by TiledArray to determine the process that owns a tile for a given `Array` object. For a process map to be valid, all tiles are owned by exactly one process and all processes must agree on this tile ownership. The exception to these rules is a replicated process map. In addition, a process map must maintain a list of local tiles.

```c++
class MyPmap : public TiledArray::Pmap {
protected:

  // Import Pmap protected variables
  using Pmap::rank_;  // The rank of this process
  using Pmap::procs_; // The number of processes
  using Pmap::size_;  // The number of tiles mapped among all processes
  using Pmap::local_; // A list of local tiles (you must initialize this in the constructor)

public:
  typedef Pmap::size_type size_type; // Key type

  // Constructor
  MyPmap(madness::World& world, size_type size);

  // Virtual destructor
  virtual ~MyPmap();

  // Returns the process that owns tile
  virtual size_type owner(const size_type tile) const;

  // Returns true if tile is owned by this process
  virtual bool is_local(const size_type tile) const;
}; // class MyPmap
```