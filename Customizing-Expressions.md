# Introduction
TiledArray has a very powerful tensor expression system, which attempts to optimize expressions by minimizing the number of permutations, minimize memory accesses, minimize temporary storage, and combining arithmetic operations. This is achieved by using heuristics, to find a near optimal solution. Thought the solution found by TiledArray can be the optimal, it is not guaranteed. TiledArray will NOT reorder operations or factorize expressions; this is the users responsibility.

Users can write their own expressions to provide custom functions or optimizations. Below is an overview of requirements for user expressions and an example.

# Expressions
There are three basic types of expressions:
* unary -- an expression that takes a single argument
* binary -- an expression that takes two arguments
* leaf -- an expression that wraps `Array` objects
Each of these expressions types has a slightly different interface but they all have very similar implementations.

# Example Expression
This example demonstrated how to construct a scaling expression. The TiledArray tile operation `Scal` is used for demonstration purposes, but you are free to substitute your own tile operation. See Customizing Tile Operations for details.

```
#include <tiledarray.h>

// Forward declarations
template <typename> class MyScalingExpr;
template <typename Arg> class MyScalingEngine;

namespace TiledArray {
  namespace expressions {

    // Define engine types
    template <typename Arg>
    struct EngineTrait<MyScalingEngine<Arg> > :
      public UnaryEngineTrait<Arg, TiledArray::math::Scal>
    { };


    template <typename Arg>
    struct ExprTrait<ScalExpr<Arg> > : 
      public UnaryExprTrait<Arg, ScalEngine> 
    { };

  } // namespace expressions
} // namespace TiledArray

// My scaling expression engine
template <typename Arg>
class MyScalingEngine : public UnaryEngine<MyScalingEngine<Arg> > {
public:
  // Class hierarchy typedefs
  typedef MyScalingEngine<Arg> MyScalingEngine_; // This class type
  typedef UnaryEngine<MyScalingEngine_> UnaryEngine_; // Unary expression engine base type
  typedef typename UnaryEngine_::ExprEngine_ ExprEngine_; // Expression engine base type

  // Argument typedefs
  typedef typename EngineTrait<MyScalingEngine_>::argument_type argument_type; // The argument expression engine type

  // Operational typedefs
  typedef typename TiledArray::expressions::EngineTrait<MyScalingEngine_>::value_type
      value_type; // The result tile type
  typedef typename TiledArray::expressions::EngineTrait<MyScalingEngine_>::scalar_type
      scalar_type; // Tile scalar type
  typedef typename TiledArray::expressions::EngineTrait<MyScalingEngine_>::op_type
      op_type; // The tile operation type
  typedef typename TiledArray::expressions::EngineTrait<MyScalingEngine_>::policy
      policy; // The result policy type
  typedef typename TiledArray::expressions::EngineTrait<MyScalingEngine_>::dist_eval_type
      dist_eval_type; // The distributed evaluator type

  // Meta data typedefs
  typedef typename TiledArray::expressions::EngineTrait<MyScalingEngine_>::size_type
      size_type; // Size type
  typedef typename TiledArray::expressions::EngineTrait<MyScalingEngine_>::trange_type
      trange_type; // Tiled range type
  typedef typename TiledArray::expressions::EngineTrait<MyScalingEngine_>::shape_type
      shape_type; // Shape type
  typedef typename TiledArray::expressions::EngineTrait<MyScalingEngine_>::pmap_interface
      pmap_interface; // Process map interface type

private:

  scalar_type factor_; // Scaling factor

public:

  // Constructor
  template <typename A>
  MyScalingEngine(const MyScalingExpr<A>& expr) :
    UnaryEngine_(expr), factor_(expr.factor())
  { }

  // Non-permuting shape factory function
  shape_type make_shape() const {
    return UnaryEngine_::arg_.shape().scale(factor_);
  }

  // Permuting shape factory function
  shape_type make_shape(const Permutation& perm) const {
    return UnaryEngine_::arg_.shape().scale(factor_, perm);
  }

  // Non-permuting tile operation factory function
  op_type make_tile_op() const { return op_type(factor_); }

  // Permuting tile operation factory function
  op_type make_tile_op(const Permutation& perm) const { return op_type(perm, factor_); }

  // Expression identification tag used for printing
  std::string make_tag() const {
    std::stringstream ss;
    ss << "[" << factor_ << "] ";
    return ss.str();
  }

}; // class MyScalingEngine

// Scaling expression
template <typename Arg>
class ScalExpr : public UnaryExpr<ScalExpr<Arg> > {
public:
  typedef MyScalingExpr<Arg> MyScalingExpr_; // This class type
  typedef UnaryExpr<MyScalingExpr_> UnaryExpr_; // Unary base class type
  typedef typename TiledArray::expressions::ExprTrait<MyScalingExpr_>::argument_type argument_type; // The argument expression type
  typedef typename TiledArray::expressions::ExprTrait<MyScalingExpr_>::engine_type engine_type; // Expression engine type
  typedef typename TiledArray::expressions::ExprTrait<MyScalingExpr_>::scalar_type scalar_type; // Scalar type

private:

  scalar_type factor_; ///< The scaling factor

  // Not allowed
  ScalExpr_& operator=(const ScalExpr_&);

public:

  // Constructors

  MyScalingExpr(const argument_type& arg, const scalar_type factor) :
    UnaryExpr_(arg), factor_(factor)
  { }

  MyScalingExpr(const MyScalingExpr_& other, const scalar_type factor) :
    UnaryExpr_(other), factor_(other.factor_ * factor)
  { }

  MyScalingExpr(const MyScalingExpr_& other) : UnaryExpr_(other), factor_(other.factor_) { }

  /// Scaling factor accessor
  scalar_type factor() const { return factor_; }

}; // class MyScalingExpr
```