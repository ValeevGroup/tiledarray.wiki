# User Defined Tiles

##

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

} // namespace MyNamespace
```

In addition to the above object interface, the following arithmetic functions must also be defined for custom tile types.

```c++
namespace MyNamespace {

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
  MyTile::value_type trace(const MyTile& arg);
  // foreach(i) result += arg[i]
  MyTile::value_type sum(const MyTile& arg);
  // foreach(i) result *= arg[i]
  MyTile::value_type prod(const MyTile& arg);
  // foreach(i) result += arg[i] * arg[i]
  MyTile::value_type norm_sqared(const MyTile& arg);
  // sqrt(norm_squared(arg))
  MyTile::value_type norm(const MyTile& arg);
  // foreach(i) result = max(result, arg[i])
  MyTile::value_type max(const MyTile& arg);
  // foreach(i) result = min(result, arg[i])
  MyTile::value_type min(const MyTile& arg);
  // foreach(i) result = max(result, abs(arg[i]))
  MyTile::value_type abs_max(const MyTile& arg);
  // foreach(i) result = max(result, abs(arg[i]))
  MyTile::value_type abs_min(const MyTile& arg);
  // foreach(i) result += left[i] * right[i]
  MyTile::numeric_type norm_sqared(const MyTile& left, const MyTile& right);
  
} // MyNamespace
```