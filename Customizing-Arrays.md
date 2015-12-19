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
  typedef TiledArray::UnaryInterface<UnaryTileOp_> UnaryInterface_;                 // Base class type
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
  typedef TiledArray::BinaryInterface<BinaryTileOp_> BinaryInterface_;                      // Interface base class type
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
typename TiledArray::BinaryExpr<Left, Right, BinaryTileOp>::type
my_binary_function(const Left& left, const Right& right) {
  typename TiledArray::BinaryExpr<Left, Right, BinaryTileOp>::op_type op;
  return TiledArray::BinaryExpr<Left, Right, BinaryTileOp>::make(left, right, op);
}
```

# User Defined Tiles

The default tile type of `TiledArray::Array` is `TiledArray::Tensor`. However, TiledArray supports using user-defined types as tiles.
There are few scenarios where one would like to provide a non-standard type as a tile; for example,
user wants to provide a more efficient implementation of certain operations on tiles.
There are two modes of user-defined types that can be used as tiles: types that store the data elements explicitly (“data tiles”)
and types that generate a data tile as needed (“lazy evaluation tiles”).

## User-Defined Data Tiles

Any user-defined tensor type can play a role of a data tile provided it matches the same concept as `TiledArray::Tensor`. For brevity, instead of an actual concept spec here is an example of a custom tile type that meets the concept spec.

```c++
class MyTensor {
public:
  // Typedefs
  typedef MyTensor eval_type;             // The type used when evaluating expressions
  typedef TiledArray::Range range_type; // Tensor range type
  typedef ... value_type;               // Element type
  typedef ... numeric_type;             // The scalar type that is compatible with value_type
  typedef ... size_type;                // Size type

public:

  // Default constructors (may be uninitialized)
  MyTensor();

  // Shallow copy constructor; see MyTensor::clone() for deep copy
  MyTensor(const MyTensor& other);

  // Shallow assignment operator; see MyTensor::clone() for deep copy
  MyTensor& operator=(const MyTensor& other);

  // Deep copy
  MyTensor clone() const;

  // Tile range accessor
  const range_type& range() const;

  // Number of elements in the tile
  size_type size() const;

  // Initialization check. False if the tile is fully initialized.
  bool empty() const;

  // MADNESS compliant serialization
  template <typename Archive>
  void serialize(Archive& ar);

  // Permutation operation

  // result[perm ^ i] = (*this)[i]
  MyTensor permute(const TiledArray::Permutation& perm) const;

  // Scaling operations

  // result[i] = (*this)[i] * factor
  MyTensor scale(const numeric_type factor) const;
  // result[perm ^ i] = (*this)[i] * factor
  MyTensor scale(const numeric_type factor, const TiledArray::Permutation& perm) const;
  // (*this)[i] *= factor
  MyTensor& scale_to(const numeric_type factor) const;

  // Addition operations

  // result[i] = (*this)[i] + right[i]
  MyTensor add(const MyTensor& right) const;
  // result[i] = ((*this)[i] + right[i]) * factor
  MyTensor add(const MyTensor& right, const numeric_type factor) const;
  // result[i] = (*this)[i] + value
  MyTensor add(const value_type& value) const;

  // result[perm ^ i] = (*this)[i] + right[i]
  MyTensor add(const MyTensor& right, const TiledArray::Permutation& perm) const;
  // result[perm ^ i] = ((*this)[i] + right[i]) * factor
  MyTensor add(const MyTensor& right, const numeric_type factor, const TiledArray::Permutation& perm) const;
  // result[perm ^ i] = (*this)[i] + value
  MyTensor add(const value_type& value, const TiledArray::Permutation& perm) const;

  // (*this)[i] += right[i]
  MyTensor& add_to(const MyTensor& right) const;
  // ((*this)[i] += right[i]) *= factor
  MyTensor& add_to(const MyTensor& right, const numeric_type factor) const;
  // (*this)[i] += value
  MyTensor& add_to(const value_type& value) const;

  // Subtraction operations

  // result[i] = (*this)[i] - right[i]
  MyTensor subt(const MyTensor& right) const;
  // result[i] = ((*this)[i] - right[i]) * factor
  MyTensor subt(const MyTensor& right, const numeric_type factor) const;
  // result[i] = (*this)[i] - value
  MyTensor subt(const value_type& value) const;

  // result[perm ^ i] = (*this)[i] - right[i]
  MyTensor subt(const MyTensor& right, const TiledArray::Permutation& perm) const;
  // result[perm ^ i] = ((*this)[i] - right[i]) * factor
  MyTensor subt(const MyTensor& right, const numeric_type factor, const TiledArray::Permutation& perm) const;
  // result[perm ^ i] = (*this)[i] - value
  MyTensor subt(const value_type value, const TiledArray::Permutation& perm) const;

  // (*this)[i] -= right[i]
  MyTensor& subt_to(const MyTensor& right);
  // ((*this)[i] -= right[i]) *= factor
  MyTensor& subt_to(const MyTensor& right, const numeric_type factor);
  // (*this)[i] -= value
  MyTensor& subt_to(const value_type& value);

  // Multiplication operations

  // result[i] = (*this)[i] * right[i]
  MyTensor mult(const MyTensor& right) const;
  // result[i] = ((*this)[i] * right[i]) * factor
  MyTensor mult(const MyTensor& right, const numeric_type factor) const;

  // result[perm ^ i] = (*this)[i] * right[i]
  MyTensor mult(const MyTensor& right, const TiledArray::Permutation& perm) const;
  // result[perm^ i] = ((*this)[i] * right[i]) * factor
  MyTensor mult(const MyTensor& right, const numeric_type factor, const TiledArray::Permutation& perm) const;

  // *this[i] *= right[i]
  MyTensor& mult_to(const MyTensor& right);
  // (*this[i] *= right[i]) *= factor
  MyTensor& mult_to(const MyTensor& right, const numeric_type factor);

  // Negation operations

  // result[i] = -((*this)[i])
  MyTensor neg() const;
  // result[perm ^ i] = -((*this)[i])
  MyTensor neg(const TiledArray::Permutation& perm) const;
  // arg[i] = -((*this)[i])
  MyTensor& neg_to();

  // Contraction operations

  // GEMM operation with fused indices as defined by gemm_config; multiply this by other, return the result
  MyTensor gemm(const MyTensor& other, const numeric_type factor,
                const TiledArray::math::GemmHelper& gemm_config) const;

  // GEMM operation with fused indices as defined by gemm_config; multiply left by right, store to this
  MyTensor& gemm(const MyTensor& left, const MyTensor& right, const numeric_type factor,
                 const TiledArray::math::GemmHelper& gemm_config);

  // Reduction operations

  // Sum of hyper diagonal elements
  numeric_type trace() const;
  // foreach(i) result += arg[i]
  numeric_type sum() const;
  // foreach(i) result *= arg[i]
  numeric_type prod() const;
  // foreach(i) result += arg[i] * arg[i]
  numeric_type squared_norm() const;
  // sqrt(squared_norm(arg))
  numeric_type norm() const;
  // foreach(i) result = max(result, arg[i])
  numeric_type max() const;
  // foreach(i) result = min(result, arg[i])
  numeric_type min() const;
  // foreach(i) result = max(result, abs(arg[i]))
  numeric_type abs_max() const;
  // foreach(i) result = max(result, abs(arg[i]))
  numeric_type abs_min() const;
  // foreach(i) result += left[i] * right[i]
  numeric_type squared_norm(const MyTensor& right) const;
  
} // class MyTensor
```

It is also possible to implement most of the concept requirements non-intrusively, by providing free functions. This can be helpful if you want to use an existing tensor class as a tile. Here’s an example of how to implement MyTensor without member functions:

```c++
class MyTensor {
public:
  // Typedefs
  typedef TiledArray::Range range_type; // Tensor range type
  typedef ... value_type;               // Element type
  typedef ... numeric_type;             // The scalar type that is compatible with value_type
  typedef ... size_type;                // Size type

public:

  // Default constructors (may be uninitialized)
  MyTensor();

  // Shallow copy constructor; see MyTensor::clone() for deep copy
  MyTensor(const MyTensor& other);

  // Shallow assignment operator; see MyTensor::clone() for deep copy
  MyTensor& operator=(const MyTensor& other);

  // Deep copy
  MyTensor clone() const;

  // Tile range accessor
  const range_type& range() const;

  // Number of elements in the tile
  size_type size() const;

  // Initialization check. False if the tile is folly initialized.
  bool empty() const;

  // MADNESS compliant serialization
  template <typename Archive>
  void serialize(Archive& ar);

  // Scaling operations

  // result[i] = (*this)[i] * factor
  MyTensor scale(const numeric_type factor) const;
  // result[perm ^ i] = (*this)[i] * factor
  MyTensor scale(const numeric_type factor, const TiledArray::Permutation& perm) const;
  // (*this)[i] *= factor
  MyTensor& scale_to(const numeric_type factor) const;

} // class MyTensor

namespace TiledArray {

  // MyTensor is used directly evaluate expressions (see also Lazy Tiles section below)
  struct expression_traits<MyTensor> {
      typedef MyTensor eval_type;
  };

  namespace math {

  // Permutation operation

  // returns a tile for which result[perm ^ i] = tile[i]
  MyTensor permute(const MyTensor& tile,
                   const TiledArray::Permutation& perm);

  // Addition operations

  // result[i] = arg1[i] + arg2[i]
  MyTensor add(const MyTensor& arg1,
               const MyTensor& arg2);
  // result[i] = (arg1[i] + arg2[i]) * factor
  MyTensor add(const MyTensor& arg1,
               const MyTensor& arg2,
               const MyTensor::value_type factor);
  // result[i] = arg[i] + value
  MyTensor add(const MyTensor& arg,
               const MyTensor::value_type& value);

  // result[perm ^ i] = arg1[i] + arg2[i]
  MyTensor add(const MyTensor& arg1,
               const MyTensor& arg2,
               const TiledArray::Permutation& perm);
  // result[perm ^ i] = (arg1[i] + arg2[i]) * factor
  MyTensor add(const MyTensor& arg1,
               const MyTensor& arg2,
               const MyTensor::numeric_type factor,
               const TiledArray::Permutation& perm);
  // result[perm ^ i] = arg[i] + value
  MyTensor add(const MyTensor& arg,
               const MyTensor::value_type& value,
               const TiledArray::Permutation& perm);

  // result[i] += arg[i]
  void add_to(MyTensor& result,
              const MyTensor& arg);
  // (result[i] += arg[i]) *= factor
  void add_to(MyTensor& result,
              const MyTensor& arg,
              const MyTensor::numeric_type factor);
  // result[i] += value
  void add_to(MyTensor& result,
              const MyTensor::value_type& value);

  // Subtraction operations

  // result[i] = arg1[i] - arg2[i]
  MyTensor subt(const MyTensor& arg1,
                const MyTensor& arg2);
  // result[i] = (arg1[i] - arg2[i]) * factor
  MyTensor subt(const MyTensor& arg1,
                const MyTensor& arg2,
                const MyTensor::numeric_type factor);
  // result[i] = arg[i] - value
  MyTensor subt(const MyTensor& arg,
                const MyTensor::value_type& value);

  // result[perm ^ i] = arg1[i] - arg2[i]
  MyTensor subt(const MyTensor& arg1,
                const MyTensor& arg2,
                const TiledArray::Permutation& perm);
  // result[perm ^ i] = (arg1[i] - arg2[i]) * factor
  MyTensor subt(const MyTensor& arg1,
                const MyTensor& arg2,
                const MyTensor::numeric_type factor,
                const TiledArray::Permutation& perm);
  // result[perm ^ i] = arg[i] - value
  MyTensor subt(const MyTensor& arg,
                const MyTensor::value_type value,
                const TiledArray::Permutation& perm);

  // result[i] -= arg[i]
  void subt_to(MyTensor& result,
               const MyTensor& arg);
  // (result[i] -= arg[i]) *= factor
  void subt_to(MyTensor& result,
               const MyTensor& arg,
               const MyTensor::numeric_type factor);
  // result[i] -= value
  void subt_to(MyTensor& result,
               const MyTensor::value_type& value);

  // Multiplication operations

  // result[i] = arg1[i] * arg2[i]
  MyTensor mult(const MyTensor& arg1,
                const MyTensor& arg2);
  // result[i] = (arg1[i] * arg2[i]) * factor
  MyTensor mult(const MyTensor& arg1,
                const MyTensor& arg2,
                const MyTensor::numeric_type factor);

  // result[perm ^ i] = arg1[i] * arg2[i]
  MyTensor mult(const MyTensor& arg1,
                const MyTensor& arg2,
                const TiledArray::Permutation& perm);
  // result[perm^ i] = (arg1[i] * arg2[i]) * factor
  MyTensor mult(const MyTensor& arg1,
                const MyTensor& arg2,
                const MyTensor::numeric_type factor,
                const TiledArray::Permutation& perm);

  // result[i] *= arg[i]
  void mult_to(MyTensor& result,
               const MyTensor& arg);
  // (result[i] *= arg[i]) *= factor
  void mult_to(MyTensor& result,
               const MyTensor& arg,
               const MyTensor::numeric_type factor);

  // Negation operations

  // result[i] = -(arg[i])
  MyTensor neg(const MyTensor& arg);
  // result[perm ^ i] = -(arg[i])
  MyTensor neg(const MyTensor& arg,
               const TiledArray::Permutation& perm);
  // result[i] = -(result[i])
  void neg_to(MyTensor& result);

  // Contraction operations

  // GEMM operation with fused indices as defined by gemm_config; multiply arg1 by arg2, return the result
  MyTensor gemm(const MyTensor& arg1,
                const MyTensor& arg2,
                const MyTensor::numeric_type factor,
                const TiledArray::math::GemmHelper& gemm_config);

  // GEMM operation with fused indices as defined by gemm_config; multiply left by right, store to result
  void gemm(MyTensor& result,
            const MyTensor& arg1,
            const MyTensor& arg2,
            const MyTensor::numeric_type factor,
            const TiledArray::math::GemmHelper& gemm_config);


  // Reduction operations

  // Sum of hyper diagonal elements
  MyTensor::numeric_type trace(const MyTensor& arg);
  // foreach(i) result += arg[i]
  MyTensor::numeric_type sum(const MyTensor& arg);
  // foreach(i) result *= arg[i]
  MyTensor::numeric_type prod(const MyTensor& arg);
  // foreach(i) result += arg[i] * arg[i]
  MyTensor::numeric_type squared_norm(const MyTensor& arg);
  // sqrt(squared_norm(arg))
  MyTensor::numeric_type norm(const MyTensor& arg);
  // foreach(i) result = max(result, arg[i])
  MyTensor::numeric_type max(const MyTensor& arg);
  // foreach(i) result = min(result, arg[i])
  MyTensor::numeric_type min(const MyTensor& arg);
  // foreach(i) result = max(result, abs(arg[i]))
  MyTensor::numeric_type abs_max(const MyTensor& arg);
  // foreach(i) result = max(result, abs(arg[i]))
  MyTensor::numeric_type abs_min(const MyTensor& arg);
  // foreach(i) result += left[i] * right[i]
  MyTensor::numeric_type squared_norm(const MyTensor& arg1, const MyTensor& arg2);
  
```

## User-Defined Lazy Tiles

Lazy tiles are used to by `TiledArray::Array` to generate data tiles that are then fed into arithmetic operations. Data tiles are generated only when they are needed and discarded immediately after use. Common uses for lazy tiles include computing tiles data on-the-fly or by reading it from disk.

The main requirements of lazy tiles are:

1. `typedef ... eval_type`, which is the data tile type (e.g. TiledArray::Tensor).
2. `eval_type` cannot be the same object type as the lazy tile itself.
3. `operator eval_type() const`, which is the function used to generate the data tile.

Lazy tiles should have the following interface.

```c++
class MyLazyTile {
public:
  typedef ... eval_type; // The data tile to which this tile will be converted to; typically TiledArray::Tensor
                         // Can instead define TiledArray::expression_traits<MyLazyTile>::eval_type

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

  // Permute shape
  MyShape perm(const TiledArray::Permutation& perm);

  // Scale shape
  template <typename Scalar>
  MyShape scale(const Scalar factor);

  // Scale and permute shape
  template <typename Scalar>
  MyShape scale(const Scalar factor, const TiledArray::Permutation& perm);

  // Add shapes
  MyShape add(const MyShape& right);

  // Add shapes and permute the result
  MyShape add(const MyShape& right, const TiledArray::Permutation& perm);

  // Add and scale shapes
  template <typename Scalar>
  MyShape add(const MyShape& right, const Scalar factor);

  // Add and scale shapes, and permute the result
  template <typename Scalar>
  MyShape add(const MyShape& right, const Scalar factor, const TiledArray::Permutation& perm);

  // Add a constant to a shape
  template <typename Scalar>
  MyShape add(const Scalar value)

  // Add a constant to and scale a shape, and permute the result
  template <typename Scalar>
  MyShape add(const Scalar value, const TiledArray::Permutation& perm);

  // Subtract shapes
  MyShape subt(const MyShape& right);

  // Subtract shapes, and permute the result
  MyShape subt(const MyShape& right, const TiledArray::Permutation& perm);

  // Subtract and scale shapes 
  template <typename Scalar>
  MyShape subt(const MyShape& right, const Scalar factor);

  // Subtract and scale shapes, and permute the result
  template <typename Scalar>
  MyShape subt(const MyShape& right, const Scalar factor, const TiledArray::Permutation& perm);

  // Subtract a constant value
  template <typename Scalar>
  MyShape subt(const Scalar value);

  // Subtract a constant value, and permute the result
  template <typename Scalar>
  MyShape subt(const Scalar value, const TiledArray::Permutation& perm);

  // Multiply shapes
  MyShape mult(const MyShape& right);

  // Multiply shapes, and permute the result
  MyShape mult(const MyShape& right, const TiledArray::Permutation& perm);

  // Multiply and scale shapes
  template <typename Scalar>
  MyShape mult(const MyShape& right, const Scalar factor);

  // Multiply and scale shapes, and permute the result
  template <typename Scalar>
  MyShape mult(const MyShape& right, const Scalar factor, const TiledArray::Permutation& perm);

  // Contract and scale shapes
  template <typename Scalar>
  MyShape gemm(const MyShape& right, const Scalar factor,
      const TiledArray::math::GemmHelper& gemm_helper);

  // Contract and scale shapes, and permute the result
  template <typename Scalar>
  MyShape gemm(const MyShape& right, const Scalar factor, 
      const TiledArray::math::GemmHelper& gemm_helper, const TiledArray::Permutation& perm);
}; // class MyShape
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