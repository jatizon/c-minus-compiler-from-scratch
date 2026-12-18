# C- Compiler from Scratch

A from-scratch implementation of a C- compiler, built bottom-up with no external dependencies in the project code itself: custom data structures, a regex engine, and automata theory are implemented first, as the foundation for the compiler front end.

## Status

Work in progress. Implemented and tested so far:

- **Data structures** (`src/data_structures/`): generic vector, stack, queue, and hashmap in C
- **Helpers** (`src/helpers/`): string, hash, and math utilities
- **Regex engine** (`src/regex/`): regex parsing to reverse Polish notation, AST construction
- **Automata** (`src/automata/`): Thompson construction (regex → NFA) and automaton operations

The lexer/parser/code-generation stages of the compiler are not in the repository yet.

## Tech stack

- C11 for the implementation, C++17 for the tests
- CMake build, GoogleTest test suites (fetched by CMake)

## How to build and test

```bash
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

This builds and runs the data-structures, helpers, regex, and automata test suites.

## Architecture

The project is layered so each stage only depends on the ones below it: data structures and helpers at the bottom, then the regex engine (shunting-yard to RPN, then an AST), then Thompson construction turning regexes into NFAs — the same machinery a lexer needs to tokenize source code.
