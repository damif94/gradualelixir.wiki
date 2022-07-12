# Welcome to the gradualelixir wiki!

## Introduction

This project was carried out in the context of my bachelor's degree thesis at the Engineering Faculty on UDELAR (Universidad de la República, Uruguay). The main objective was to adapt the gradual typing descipline to the (Elixir programming language)[https://elixir-lang.org/], in a careful way so as to endow the designed type system with:
- **Type safety** that prevents typing errors to ocurr during type-checked programs
- **The Static Gradual Guarantee**, that consitutes a crutial quality-assurance condition about the gradualization process

Moreover, a cast enrichement translation was defined for the type-checked programs, in a similar fashion to the cast calculus for gradually-typed languages found in the literature. This allows to ensure type safety even for untyped programs, by instead throwing cast errors, that are less severe and more desirable for a number of reasons. Even if we don't bring the proof (maybe in the future!), we believe that the design of the cast enrichement translation will make the Dynamic Gradual Guarantee to also hold.

## Implementation

The implementation of the project can be considered as divided in these layers:
- **The type checker** was implemented in python for personal convenience in a tight-schedule context.
- **The cast enrichement** translation was written in python because it is consitutes a plugin for the type checker.
- **The cast semantics** was implemented indirectly by defining a macro for the elixir language (and therefore, written in Elixir).

Even if it was possible to write the type checker and the cast enrichement as a single process, they were divided mainly beacuse it is easier for a reader to understand them in isolation, and the cast enrichement as a _consumer_ of the type checker process.