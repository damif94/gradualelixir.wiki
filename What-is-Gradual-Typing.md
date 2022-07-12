Gradual Typing, as explained in the article [What is Gradual Typing](https://wphomes.soic.indiana.edu/jsiek/what-is-gradual-typing/) written by one of its creators, Jeremy Siek, is a typing discipline that allows type annotations to be omitted on some (maybe all!) portions of the codebase. In that same article (you should definitely read it before continuing!), it is argued how this variation could have beneficial effects on the developing process as well the maintainability of the codebases it's applied on. My personal view is that, just as architectural patterns are not always recommended to be followed strictly, similar recommendations may apply to typing disciplines.

# Static vs Dynamic
Languages that are usually referred to as statically typed, like Java or Haskell, are the ones on which every expression's types are known before the programs are actually run. The type checking process, which endows a type for each of the expressions, happens within a compiling process most of the time, and grants every one of them with a type that it can safely guess by following a predefined set of rules that make the program correct under some well-defined subset of runtime errors.

In contrast, dynamically-typed languages are the ones typically don't keep any track of the types of it's expressions, and just make type assessments during runtime, when executing expressions whose result that would make no sense (for example, applying an arithmetical operations where one of the arguments is a function). That way, the programmer is made responsible for the type-correctness of his programs.

It would actually be misguided to classify a program as statically or dynamically typed based on it having type annotations, because of two reasons:
* Some statically-typed languages use type checkers (like GHC for Haskell) that are powerful enough to provide type inference, so even if no annotations are written, the program may nevertheless be able to guess them.
* Some dynamic-languages, like Elixir or Python, have community-driven static analysis tools that make use of type annotations, but as they are not part of the compiler, it could decide to throw these away before compiling the programs.

However, these reasons will be ignored when introducing Gradual Typing for simplicity purposes.

# Gradual Typing
The gradual typing discipline designed by Jeremy Siek and Walid Taha aims to bring both static and dynamic typing together by introducing the dynamic type, `any`, that should reflect the values whose type was not statically guessed. Moreover, the dynamic type should be a first-order citizen of the type system; for instance, `[any]` will be thought as the type of lists with items lacking type information and `{integer, any}` as the type of tuples with size two with `integer` values on the first component.

We can at least peek how this design achieves the desired blend between static and dynamic programs:
- Portions of the code with no dynamic type on its annotations should work seamlessly for the type checker
- Portions of the code with the dynamic type in their annotations will make the type checker apply the rules without caring what's annotated with `any`
- Portions of the code with no annotations can be regarded as of type `any` for the type-checker.

In order to grant the desired semantics to the extension of the type system with the dynamic type, work must be done in adapting the type checker to use the dynamic type as if it was _consistent_ with any other type. That way, _the consistency rule_ show be admitted:

**From `any ~ t` and `e: any` we should be able to derive `e: t`, where `t` stands for
_any_ type**.

Moreover, as `any` is a first order citizen of the type syntax, the consistency relation `~` should be extended by recursion to cover more complex scenarios.


This last consideration is hopefully enough to see that adapting the rules to the gradual setting is not trivial. There is a plethora of design choices and extensions to the current one, that have also been studied in recent years motivated by languages with complex type systems and syntactic constructs.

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
