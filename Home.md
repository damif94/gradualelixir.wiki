# Welcome to the gradualelixir wiki!

## Introduction

This project was carried out in the context of my bachelor's degree thesis at the Engineering Faculty on UDELAR (Universidad de la República, Uruguay). The main objective was to adapt the gradual typing descipline to the (Elixir programming language)[https://elixir-lang.org/], in a careful way so as to endow the designed type system with:
- **Type safety** that prevents typing errors to ocurr during type-checked programs
- **The Static Gradual Guarantee**, that consitutes a crutial quality-assurance condition about the gradualization process

Moreover, a cast enrichement translation was defined for the type-checked programs, in a similar fashion to the cast calculus for gradually-typed languages found in the literature. This allows to ensure type safety even for untyped programs, by instead throwing cast errors, that are less severe and more desirable for a number of reasons. Even if we don't bring the proof (maybe in the future!), we believe that the design of the cast enrichement translation will make the Dynamic Gradual Guarantee to also hold.

Instead of setting the whole Elixir syntax as our aim, we decided to focus on a restricted portion of the language -which is still Turing-complete, though- for two different reasons:
- In order to establish the desirable formal properties for our system, deeper research should be carried out to make our design still correct for some constructs that are available on the full syntax (multiple clauses for function definitions, for instance).
- Even though a lot of the full syntax would follow mostly straightforward with the current design, the time that I could devote to this thesis are way to limited to cover them.


## Implementation

The implementation of the project can be considered as divided in these layers:
- **The type checker** was implemented in python for personal convenience in a tight-schedule context.
- **The cast enrichement** translation was written in python because it is consitutes a plugin for the type checker.
- **The cast semantics** was implemented indirectly by defining a macro for the elixir language (and therefore, written in Elixir).

Even if it was possible to write the type checker and the cast enrichement as a single process, they were divided mainly beacuse it is easier for a reader to understand them in isolation, and the cast enrichement as a _consumer_ of the type checker process.

I am conscious that the implementation is far from being ready to be used for real-world codebases, because it wasn't written with a focus on efficiency and we have no tests under load conditions or benchmarks available. My view is that it's value lies more on the methodology than anything else.
