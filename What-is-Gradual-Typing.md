Gradual Typing, as explained in the article [What is Gradual Typing](https://wphomes.soic.indiana.edu/jsiek/what-is-gradual-typing/) written by one of its creators, Jeremy Siek, is a typing discipline that allows type annotations to be omitted on any portions of the codebase. In that same article (you should definitely read it before continuing!), it is argued that this possibility could have beneficial effects on the developing process as well the maintainability of the codebases it's applied on. My personal view is that, just as architectural patterns are not always recommended to be followed strictly, similar recommendations may apply to typing disciplines.

# Static vs Dynamic
Statically typed languages are usually considered as the ones on which every expression's types are known before the programs are actually run. The type checking process happens most of the time within a compiling process, and grants every expression with a type that it can safely guess by following a predefined set of rules that make the program correct modulo some well-defined subset of runtime errors (for instance, Java doesn't prevent `NullPointerException` to be thrown).

In contrast, dynamically-typed languages typically don't keep any track of the types of its expressions, and just make type assessments during runtime, thus preventing execution results that would make no sense (for example, applying arithmetical operations where one of the arguments is a function value). That way, the programmer is made responsible for the whole type-correctness of what he writes.

It would actually be misguided to classify a program as statically or dynamically typed based on it having type annotations, because of two reasons:
* Some statically-typed languages use type checkers (like GHC for Haskell) that are powerful enough to provide type inference, so even if no annotations are added, the program may nevertheless be able to guess them all.
* Some dynamic-languages, like Elixir or Python, have community-driven static analysis tools that make use of type annotations, but as they are not part of the compiler, these are ignored in runtime.

However, these reasons will be ignored when introducing Gradual Typing for simplicity purposes.

# Gradual Typing
The gradual typing discipline designed by Jeremy Siek and Walid Taha aims to bring both static and dynamic typing together by introducing the dynamic type, `any`, that should be used when no type guess is desired from the type checker. Moreover, they make the dynamic type a first-order citizen of the type syntax, so it can be used in combination with any available type constructor; for instance, `[any]` will be the type of lists with no static type information about its items and `{integer, any}` the type of size-two tuples with `integer` values on the first component.

We can have a sense of how this design achieves the desired blend between static and dynamic programs:
- Portions of the code with no dynamic type on its annotations should work as if they were static
- Portions of the code using the dynamic type in their annotations will make the type checker apply the rules ignoring what's annotated with `any`

In order to grant the type checker with this behavior, work must be done in adapting the rules to consider the dynamic type as if it was _consistent_ with any other type. That way, _the consistency rule_ should be admitted:

**From `any ~ t` and `e: any` we should be able to derive `e: t`, where `t` stands for
_any_ type**.

Moreover, as `any` is a first order citizen of the type syntax, the consistency relation `~` should be pushed by recursion on complex types. That way we can make `{integer, [any]} ~ {any, [boolean]}`, for instance.


We have introduced the basic idea. Gradual typing has grown into a bast research area, motivated by bringing gradual typing into languages that involve complex type systems and different syntactic constructs. [This index](https://github.com/samth/gradual-typing-bib/blob/master/README.md) contains all the papers published about the topic, to the date.

# Semantics of Gradual Typed Programs
It is not difficult to see that, with no further adaptations, the gradually typed system we have introduced in the last section -that allows programs with combinations of statically and dynamically typed portions of the code- still carries undesirable properties. Let's take the following elixir code as example:

```elixir
defmodule Demo do
 @spec foo(integer) :: integer
 def plus1(x) do
   x + 1
 end

 @spec untyped_true :: any
 def untyped_true() do
   true
 end

 @spec main :: any
 def main() do
   plus1(untyped_true())
 end
end
```

Even if `plus1` is a statically typed function, when running `Demo.main()` we will have an `ArithmeticError` exception be thrown on its body. That way, we have statically typed code with (at least partially) dynamic behavior that can't be prevented by the gradual type checker. Even worse, if we made the `plus1` body more complex, we could have other non-expected type exceptions happen deeper in the execution call stack.

We illustrated how the statically typed part of the blend is being polluted because the runtime ignores the types when applying the consistency rule to the `plus1` call argument. Despite examples like this, many type checking-like static analysis tools, like python's mypy, don't mess with the runtime.

[Siek J, Taha W, 2007](https://link.springer.com/chapter/10.1007/978-3-540-73589-2_2) shows how it's possible, by also adapting the runtime semantics of gradually typed languages, to give a new semantics that takes advantage of the type annotations to prevent _some_ of the type errors.

The adapted semantics, referred to as the _cast calculus_ on their context, is defined in two steps:
1. Every time the consistency rule is applied by the type checker, a cast should be added into the guessed type. In the simplest case, we would have `e` being rewritten into `(e | any ~> t)`.
2. Run the cast-enriched version of the program, and every time a cast appears assert that the expression is valid for the target type. If the assertion fails, raise a `CastError`.

That way, for our example `main` would be first rewritten into
```elixir
 @spec main :: any
 def main() do
   plus1(untyped_true() | any ~> integer)
 end
```

and then, when run, the `plus1` call would throw a `CastError`.

With this modified semantics, we can show how:
- Type errors are prevented to occur
- New cast errors may appear, but they are milder than type errors since they take advantage of type annotations to be thrown as early as possible
- Cast errors will evolve into type checking errors if the typing gets strict. 

Although defining the adapted runtime semantics may seem straightforward, both the cast insertion and the cast semantics need to be carefully designed, even in the context of fairly simple scenarios that involve subtyping and function type, as is our case. For example, the left type on the cast is not needed if all the type constructors are covariant.

# The Gradual Guarantee
In [Siek et al., 2015](https://drops.dagstuhl.de/opus/volltexte/2015/5031/), the focus is put on making a survey of the major implementations of the gradual type systems on real programming languages. In that paper, that is titled "Refined Criteria for Gradual Typing", they propose a small set of well defined conditions that type systems should comply in order to be regarded as gradual. These are titled as _The Gradual Guarantee_, and can be formulated as follows.

Let's assume a module `M` that type checks correctly and a subexpression `e` of that module `M`. Let `t` be the type assigned to `e`, and also let `M'` be the same as `M` but with relaxed type annotations (that is, `M'` may choose to replace some types by `any` in the `@specs`).

1. If `e` is a subexpression for the module `M`, t 
