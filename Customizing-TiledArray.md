# User Defined Tiles

TiledArray supports user defined tile types. User defined tiles must match the interface of TiledArray Tensor in order to be compatible with existing infrastructure. TiledArray assumes that copies of tiles are shallow copies, and deep copies are performed by `clone()`.

Below is the minimum interface for custom tiles.

#### Key

##### Template parameters
`Op` --- Element-wise operation type  
`Index` --- An array type coordinate index type (e.g. std::array, std::vector, or c-style arrays)

##### Function parameters
`other` --- Tiles that will be copied  
`arg` --- Argument in a binary mathematical operation  
`left` --- Left-hand argument in a binary mathematical operation  
`right` --- Right-hand argument in a binary mathematical operation  
`op` --- An element wise operation (may be a function, function pointer, or functor)  
`perm` --- A permutation object  
`i` --- An element index (may be an integral type or an array type)

```C++
class MyTile {
public:
  typedef MyTile eval_type;    // The type used when evaluating expressions
  typedef ... range_type;       // Tensor range type
  typedef ... value_type;       // Element type
  typedef ... numeric_type;     // The numeric type that supports T
  typedef ... const_reference;  // Element const reference type
  typedef ... reference;        // Element reference type
  typedef ... const_iterator;   // Const iterator type
  typedef ... iterator;         // Iterator type
  typedef ... difference_type;  // Difference type (C++ std lib compliance)
  typedef ... const_pointer;    // Const data pointer type
  typedef ... pointer;          // Data pointer type
  typedef ... size_type;        // Size type (C++ std lib compliance)

public:

  // Constructors

  MyTile();
  explicit MyTile(const Range& r, const value_type& v = value_type());
  template <typename Op> MyTile(const MyTile& arg, const Op& op);
  template <typename Op> MyTile(const MyTile& arg, const Op& op, const Permutation& perm);
  template <typename Op> MyTile(const MyTile& left, const MyTile& right, const Op& op);
  template <typename Op> MyTile(const MyTile& left, const MyTile& right, const Op& op, const Permutation& perm);
  MyTile(const MyTile& other);

  // Copy

  MyTile& operator=(const MyTile& other);
  MyTile clone() const;

  // Size information

  const range_type& range() const;
  size_type size() const;

  // Element access operator

  const_reference operator[](const size_type i) const;
  reference operator[](const size_type i);
  template <typename Index>
  typename madness::disable_if<std::is_integral<Index>, const_reference>::type
  operator[](const Index& i) const;
  template <typename Index>
  typename madness::disable_if<std::is_integral<Index>, reference>::type
  operator[](const Index& i);

  // Iterator factories

  const_iterator begin() const;
  iterator begin();
  const_iterator end() const;
  iterator end();

  // Initialization check

  bool empty() const;

  // Tile serialization

  template <typename Archive> void serialize(Archive& ar);

  // Binary operations

  template <typename Op>
  MyTile binary(const MyTile& right, const Op& op) const;
  template <typename Op>
  MyTile binary(const MyTile& right, const Op& op, const Permutation& perm) const;
  template <typename Op>
  MyTile& inplace_binary(const MyTile& right, const Op& op);

  // Unary operations

  template <typename Op>
  MyTile unary(const Op& op) const;
  template <typename Op>
  MyTile unary(const Op& op, const Permutation& perm) const;
  template <typename Op>
  MyTile& inplace_unary(const Op& op);

  // Permutation operation

  MyTile_ permute(const Permutation& perm) const;

  // Scaling operations

  MyTile scale(numeric_type factor) const;
  MyTile scale(numeric_type factor, const Permutation& perm) const;
  MyTile& scale_to(numeric_type factor);

  // Addition operations

  MyTile add(const MyTile& right) const;
  MyTile add(const MyTile& right, const numeric_type factor) const;
  MyTile add(const numeric_type value);

  MyTile add(const MyTile& right, const Permutation& perm) const;
  MyTile add(const MyTile& right, const numeric_type factor, const Permutation& perm) const;
  MyTile add(const numeric_type value, const Permutation& perm);

  MyTile& add_to(const MyTile& right);
  MyTile& add_to(const MyTile& right, const numeric_type factor);
  MyTile& add_to(const numeric_type value);

  // Subtraction operations

  MyTile subt(const MyTile& right) const;
  MyTile subt(const MyTile& right, const numeric_type factor) const;
  MyTile subt(const numeric_type value);

  MyTile subt(const MyTile& right, const Permutation& perm) const;
  MyTile subt(const MyTile& right, const numeric_type factor, const Permutation& perm) const;
  MyTile subt(const numeric_type value, const Permutation& perm);

  MyTile& subt_to(const MyTile& right);
  MyTile& subt_to(const MyTile& right, const numeric_type factor);
  MyTile_& subt_to(const numeric_type value);

  // Multiplication operations

  MyTile mult(const MyTile& other) const;
  MyTile mult(const MyTile& other, const numeric_type factor) const;

  MyTile mult(const MyTile& other, const Permutation& perm) const;
  MyTile mult(const MyTile& other, const numeric_type factor, const Permutation& perm) const;

  MyTile& mult_to(const MyTile& other);
  MyTile& mult_to(const MyTile& other, const numeric_type factor);

  // Negation operations

  MyTile neg() const;
  MyTile neg(const Permutation& perm) const;
  MyTile& neg_to();

  // Contraction operations

  MyTile gemm(const MyTile& other, const numeric_type factor, const math::GemmHelper& gemm_helper) const;
  MyTile& gemm(const MyTile& left, const MyTile& right, const numeric_type factor,
    const math::GemmHelper& gemm_helper);

  // Reduction operations

  value_type trace() const;
  value_type trace(value_type value) const;
  value_type sum() const;
  value_type sum(value_type value) const;
  value_type prod() const;
  value_type prod(value_type value) const;
  value_type norm_sqared() const;
  value_type norm_sqared(value_type value) const;
  value_type norm() const;
  value_type max() const;
  value_type max(value_type value) const;
  value_type min() const;
  value_type min(value_type value) const;
  value_type abs_max() const;
  value_type abs_max(value_type value) const;
  value_type abs_min() const;
  value_type abs_min(value_type value) const;

};
```