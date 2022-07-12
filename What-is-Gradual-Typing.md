Gradual Typing, as explained in the article [What is Gradual Typing](https://wphomes.soic.indiana.edu/jsiek/what-is-gradual-typing/) written by one of it's creators, Jeremy Siek, is a typing discipline that allows type annotations to be omitted on some (maybe all!) portions of the codebase. In that same article (you should definetely read it!), it is argued how this variation could have benefitial effects on the developing process as well the maintainability of the codebases it's applied on. My personal view is that, just as architectural patterns are not always recommended to be followed strictly, similar recommendations may apply to typing disciplines.

# Static vs Dynamic
Languages that are usually refered to as statically typed, like Java or Haskell, are the ones on which every expression's types are known before the programs are actually run. The type checking process, which endows a type for each of the expressions, happens within a compling process most of the time, and grants every one of them with a type that it can safely guess by following a predefined set of rules that make the program correct under some well-defined subset of runtime errors.

In contrast, dynamically-typed languages are the ones typically don't keep any track of the types of it's expressions, and just make type asessements during runtime, when executing expressions whose result that would make no sense (for example, applying an arithmetical operations where one of the arguments is a function). That way, the programmer is made responsible for the type-correctness of his programs.

# It would be misguided to classify a program as sta
***
tically or dynamically typed based o