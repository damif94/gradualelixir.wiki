In the following section, we do an enumeration of all the syntactic constructs
that our type checker supports. We will refer to this portion as _Mini Elixir_, just to avoid verbosity.

# Mini Elixir Expressions
The following is the list of supported expressions, and a brief explaination of their semantics for those not familiar 
with Elixir lang. We encourage, nevertheless, that you back up with [the official introduction to elixir](https://elixir-lang.org/getting-started/introduction.html) for
deeper explanations and further details.

## Identifiers, Literals and Builtin Operators
We support literal values from the `integer`, `float` and `atom` classes only.
In Elixir, these three classes are disjoint, so writing `1` and `1.0` make precise reference to
the `integer` value `1` and the `float` value 1.0, correspondingly.

The `atom` values may sound familiar to you if you come from ruby; they are written as strings prepended by ":"; then `:one` and `:atom` are atoms. They come no special operations, and are mostly used as an open enumerated class.

We allow most of the unary and binary builtin operators; sadly, the type checker will disallow several meaningful use cases on some of them as part of its formal limitations. That is explained in the [The Type Checker](https://github.com/damif94/gradualelixir/wiki/The-Type-Checker) section.

[comment]: <> (## Identifiers)

[comment]: <> (Identifiers )

## Pattern Match
The pattern match ties a pattern `p` with an expression `e` in a new expression `p  = e` which could be regarded as having too purposes:
1. Test that the value represented by `e` matches the shape of `p`
2. Assign (or reassign) the variables in `p` to the values corresponding to their matched subexpressions from `e`, provided the test succeeded.

Some examples:
1. `x = 1` binds `x` to 1
2. `{x, y} = {1, x}` rebinds `x` to 1 and binds (or rebinds) `y` to the old value of `x`.
3. `{^x, y} = {1, x}` binds (or rebinds) `y` to the value of `x` provided `x` is equal to `1`.
4. `{x, x} = {1, y}` binds (or rebinds) `x` to the value of `1` provided `y` is also `1`.
5. `{x, x} = {1, 2}` raises a `MatchError` as `x` cannot be bound to both `1` and `2` at the same time.
6. `{x, {y, z}} = {1, 2}` raises a `MatchError` as `2` is not a tuple of size two.

Hopefully the examples were more or less clear about how the pattern matching process works, if not, a more comprehensive description is presented below.

### Patterns
We allow every possible syntactic construct in the patters, except for nested pattern matches. Their semantics is given by the matching conditions:
* `_` matches any value
* `x` matches any value if it was not bound in the pattern and also bounds `x` to the matched value. If it was already bound to some other value, the new matching value should match this other one.
* `^x` matches only the value that is bound outside the pattern.
* `[p1 | p2]` matches a list value if `p1` matches against the head and `p2` against the tail.
* `{p1, .., pn}` matches a tuple of size n if the corresponding tuples matches.
* `%{k1 => p1, .., kn => pn}` matches a map that has _at least_ the keys `k1, .., kn` if their corresponding values matches.

It's important, in order to avoid confusions, that pattern evaluation keeps track of two different sets of environments; the pattern environment which is initialized empty and bounds the non-pinned variables; whereas the external execution environment is used as the source for the pinned (`^x`) variables bounds.  
 
## Control Flow Operators

### If Then Else
In elixir, the precise syntax is
```elixir
if condition do
  if_expression
else
  else_expression
end
```
 where the condition must evaluate to a boolean value to define which of the two branches to evaluate and get the result from.

The tricky thing is the scope definition for the variables; any binding from the condition will be passed both to the branch that gets evaluated and also to the next expression, but any binding happening inside the branches will disappear as soon as it finishes its evaluation. 

That way

```elixir
if (x = condition) do
  x = not x
else
  z = 1
end
```
will execute 
- the if expression if `condition` is `true`, and return `false`
- the else expression if `condition` is `false`, and return 1

and will only bind `x` to `condition`.

### Cond
With the syntax 
```elixir
cond do
  condition_1 -> expression_1
  ...
  condition_n -> expression_n
end
```
this block will evaluate in order every condition, until one is satisfied,, execute the expression on the right and return its value. If no condition is satisfied, it will raise a `CondClauseError`.

In terms of binding, every condition bounds impacts only the corresponding expression environment, and the expressions bindings have no impact elsewhere.

### Case
With the syntax 
```elixir
case test_expression do
  pattern_1 -> expression_1
  ...
  pattern_n -> expression_n
end
```
the case block will first evaluate the test and match against every pattern in order, until one succeeds (it wouldn't throw a `MatchError`) , execute the expression on the right and return its value. If no match succeeds, it will raise a `CaseClauseError`.

The binding for the clauses is analogous to the cond expressions, but the `test_expression` works the same as in the if expressions.

### Code Blocks
We allow list of expressions starting with newlines, and won't mess with the inline sequencing using `;` in order to simplify the language.
If we have a block
```elixir
expression_1
...
expression_n
```
the expressions are executed in order, but every result gets discarded except for the last one, which define the whole block outcome.

Every expression affects the binding for the following ones.

## Functions and calls

### Definition Calls
```elixir
  foo(expression_1, .., expression_n)
```
will execute the module definition `foo` of arity n with the result of evaluating every expression and return its result. Just _after_ the execution, the bindings generated by each expression's evaluation will be combined with the last one taking precedence for each variable.

If the definition parameters don't match the arguments (this happens because the function parameters are patterns), a `FunctionClauseError` will be raised.

### Anonymization operator
We allow the anonymization operator, that takes module definitions and builds a higher order value with them.
The syntax is 
```elixir
  &foo/n
```

Compiler errors will be thrown as in the definition calls if there is no module function named "foo" with arity 2.


### Variable Calls
The anonymization operator may be assigned to variables, so, even if omit have no anonymous function declarations, the addition of variable calls is not superfluous.

The syntax is 
```elixir
  x.(expression_1, .. expression_n)
```

and the binding scopes are the same as for definition calls.

However, we can expect two kinds of runtime errors assotiated with this construct:
* If the variable wasn't bound to a function, `BadFunctionError` will be thrown
* If the variable was bound to a function with arity different that n , `BadArityError` will be thrown

## Function Definitions
For mini elixir, we allow just module definitions (and not anonymous functions). We do allow several definitions for foo, but they must have different arities. 

The syntax is
```elixir
  def foo(pattern_1, ... pattern_n) do
    expression
  end
```

where `pattern_1`, .., `pattern_n` are the parameters of `foo`.

When called, it will try to match every pattern in the parameters with the corresponding argument value, and generate a variable environment by combining each of outcome bindings, the last one taking precedence. 


