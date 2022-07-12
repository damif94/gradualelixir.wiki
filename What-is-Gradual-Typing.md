Gradual Typing, as explained in the article [What is Gradual Typing](https://wphomes.soic.indiana.edu/jsiek/what-is-gradual-typing/) written by one of it's creators, Jeremy Siek, is a typing discipline that allows type annotations to be omitted on some (maybe all!) portions of the codebase. In that same article (you should definetely read it before continuing!), it is argued how this variation could have benefitial effects on the developing process as well the maintainability of the codebases it's applied on. My personal view is that, just as architectural patterns are not always recommended to be followed strictly, similar recommendations may apply to typing disciplines.

# Static vs Dynamic
Languages that are usually refered to as statically typed, like Java or Haskell, are the ones on which every expression's types are known before the programs are actually run. The type checking process, which endows a type for each of the expressions, happens within a compling process most of the time, and grants every one of them with a type that it can safely guess by following a predefined set of rules that make the program correct under some well-defined subset of runtime errors.

In contrast, dynamically-typed languages are the ones typically don't keep any track of the types of it's expressions, and just make type asessements during runtime, when executing expressions whose result that would make no sense (for example, applying an arithmetical operations where one of the arguments is a function). That way, the programmer is made responsible for the type-correctness of his programs.

It would actually be misguided to classify a program as statically or dynamically typed based on it having type annotations, because of two reasons:
* Some statically-typed languages use type checkers (like GHC for Haskell) that are powerful enough to provide type inference, so even if no annotations are written, the program may nevertheless be able to guess them.
* Some dynamic-languages, like Elixir or Python, have community-driven static analysis tools that make use of type annotations, but as are not part of the complier, it could decide to throw these away before compiling the programs.

However, this reasons will be ignored when introducing Gradual Typing for simplicity purposes.

# Gradual Typing
The gradual typing discipline designed by Jeremy Siek and Walid Taha aims to come both static and dynamic typing together by introduce the dynamic type, `any`, that should reflect the values whose type was not statically guessed. Moreover, the dynamic type should be a first-order citizen of the type system; for instance, `[any]` will be tought as the type of lists with items lacking type information and `{integer, any}` as the type of tuples with size two with `integer` values on the first component.

We can at least peek how this design achieves the desired blend between static and dynamic programs:
- Portions of the code with no dynamic type on its annotations should work seamlessly for the type checker
- Portions of the code with the dynamic type in their annotations will make the type checker apply the rules without caring what's annotated with `any`
- Portions of the code with no annotations can be regarded of type `any` for the type-checker.

In order to grant the desired semantics to the extension of the type system with the dynamic type, work must be done in adapting the type checker to use the dynamic type as if it was _consistent_ with any other type. That way, from `any ~ t` and `e: any` we should be able to derive `e: t`, where `t` stands for _any_ type. But, as `any` is a fist order citizen of the type syntax, the consistency relation `~` should be extended by recursion to cover more complex scenarios. 

This last consideration is hopefully enough to see that adapting the rules to the gradual setting is not trivial. There is a plethora of design choices and extensions to the current one, that have also been studied in the recent years motivated by languages with complex type systems and syntactic constructs.

# Semantics of
It is not difficult to see that, with no further adaptations, the gradually typed system we have introduced in the last section, that is able to allow programs with combinations of statically and dynamically typed portions of the code, still carries undesirable properties. For example,
