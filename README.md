# macrosplosion

A header-only C/C++ preprocessor metaprogramming library. It provides the building blocks that the preprocessor lacks natively: conditionals, boolean logic, integer arithmetic, recursion, iteration, variadic argument counting, and tuple manipulation, all resolved at preprocessing time with zero runtime or compile-time cost.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Language](https://img.shields.io/badge/C%2B%2B-98%2B-informational)
![Header only](https://img.shields.io/badge/header--only-yes-success)

---

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [API reference](#api-reference)
- [How it works](#how-it-works)
- [Limitations](#limitations)
- [Project structure](#project-structure)
- [Building the demo](#building-the-demo)
- [License](#license)

---

## Overview

The C preprocessor is not Turing-complete by design: macros cannot call themselves, and there is no built-in `if`, loop, or counter. `macrosplosion` works around these constraints using well-established techniques (deferred expansion, obstruction, and recursive rescanning) to expose a small, consistent set of `M_`-prefixed macros.

The library targets C++98 and above, and has no dependencies beyond the compiler's preprocessor.

## Features

- **Control flow**: `M_IF`, `M_IFF`, `M_WHEN`, `M_ELSE`
- **Boolean logic**: `M_BOOL`, `M_NOT`, `M_COMPL`, `M_BITAND`
- **Arithmetic**: `M_INC`, `M_DEC`, `M_ADD`, `M_SUB` over the range `0`–`1024`
- **Recursion and iteration**: `M_EVAL`, `M_REPEAT`, `M_FOREACH`
- **Variadics**: argument counting (`M_VA_ARGS_SIZE`, up to 511 arguments) and empty-argument detection (`M_IS_EMPTY`)
- **Tuples**: size, element access, head/tail/last, push, pop, and iteration
- **Utilities**: token pasting (`M_CAT`), stringification (`M_STR`), `M_HEAD`, `M_TAIL`, `M_POP`

## Requirements

- A C++ compiler with variadic macro support (`__VA_ARGS__`). The library is verified with GCC 13 under `-std=c++98`, `c++11`, `c++17`, and `c++20`, using `-Wall -Wextra -Werror`.
- `make` (only to build the included demo).

> **Note:** Variadic macros are an extension in strict C++98. Compiling with `-pedantic` under `-std=c++98` will emit warnings. Use `-std=c++11` or newer for a pedantic-clean build.

## Installation

The library is header-only. Clone the repository and add the `includes` directory to your include path:

```sh
git clone https://github.com/Furia25/macrosplosion.git
```

```sh
c++ -std=c++98 -Imacrosplosion/includes main.cpp -o main
```

Then include the single entry point:

```cpp
#include "macrosplosion.hpp"
```

## Quick start

```cpp
#include "macrosplosion.hpp"
#include <iostream>

int main(void)
{
    // Count arguments at preprocessing time
    std::cout << M_VA_ARGS_SIZE(17, 8, 9) << std::endl;   // 3

    // Compile-time arithmetic (see "Recursive macros" below)
    int sum = M_EVAL(M_ADD(3, 4));                        // 7

    // Token pasting and stringification
    const char *s = M_STR(M_CAT(foo, bar));               // "foobar"

    return sum;
}
```

Generate repeated code:

```cpp
#define DECLARE(i, name) int name##i;

M_REPEAT(4, DECLARE, v)
// expands to: int v0; int v1; int v2; int v3;
```

Apply a macro to each element:

```cpp
#define PREFIXED(x, prefix) prefix x

M_FOREACH(PREFIXED, (pre_), a, b, c)
// expands to: pre_ a pre_ b pre_ c
```

Work with tuples:

```cpp
M_TUPLE_SIZE((a, b, c, d))            // 4
M_TUPLE_ELEMENT((a, b, c, d), 2)      // c
M_TUPLE_LAST((a, b, c, d))            // d
M_TUPLE_PUSH((a, b), c)               // (a, b, c)
M_TUPLE_PUSH_FRONT((a, b), z)         // (z, a, b)
```

## API reference

### Basics (`basics.hpp`)

| Macro | Description | Example → Result |
|---|---|---|
| `M_TRUE`, `M_FALSE` | Constants `1` and `0`. | |
| `M_EXPAND(...)` | Forces one extra expansion pass and returns its arguments. | |
| `M_EVAL(...)` | Rescans its arguments up to 1024 times. Required to run recursive macros to completion. | |
| `M_DEFER(id)` | Delays expansion of `id` by one scan. | |
| `M_OBSTRUCT(id)` | Delays expansion of `id` by two scans. | |
| `M_CAT(a, ...)` | Concatenates tokens after expanding them. | `M_CAT(foo, bar)` → `foobar` |
| `M_STR(a)` | Stringifies after expanding. | `M_STR(hello)` → `"hello"` |
| `M_IF(c)(t, f)` | Selects `t` if `c` is non-zero, otherwise `f`. | `M_IF(3)(then, else)` → `then` |
| `M_IFF(c)(t, f)` | Selects on a strict `0`/`1` condition. | `M_IFF(0)(yes, no)` → `no` |
| `M_WHEN(c)` / `M_ELSE(c)` | Expand the following group only when `c` is non-zero / zero. | |
| `M_BOOL(x)` | Normalizes a value to `0` or `1`. | `M_BOOL(5)` → `1` |
| `M_NOT(x)` | Logical negation. | `M_NOT(0)` → `1` |
| `M_COMPL(b)` | Bit complement of `0`/`1`. | |
| `M_BITAND(x)(y)` | Bitwise AND of `0`/`1` values. | |
| `M_HEAD(x, ...)` | First argument. | `M_HEAD(a, b, c)` → `a` |
| `M_TAIL(x, ...)` | All arguments but the first. | `M_TAIL(a, b, c)` → `b, c` |
| `M_POP(...)` | All arguments but the last. | `M_POP(a, b, c)` → `a , b` |
| `M_COMMA()` | Emits a literal comma. | |
| `M_REPEAT(count, macro, ...)` | Calls `macro(i, ...)` for `i` from `0` to `count - 1`. | |
| `M_FOREACH(macro, data, ...)` | Calls `macro(item, data...)` for every item. `data` is a parenthesized tuple. | |

### Arithmetic (`arithmetics/operations.hpp`)

| Macro | Description | Example → Result |
|---|---|---|
| `M_INC(x)` | Increment, for `x` in `1`–`1024`. | `M_INC(41)` → `42` |
| `M_DEC(x)` | Decrement, for `x` in `1`–`1024`. | `M_DEC(43)` → `42` |
| `M_ADD(a, b)` | Addition. Wrap in `M_EVAL`. | `M_EVAL(M_ADD(3, 4))` → `7` |
| `M_SUB(a, b)` | Subtraction. Wrap in `M_EVAL`. | `M_EVAL(M_SUB(10, 4))` → `6` |

`M_MIN_INT` (`0`) and `M_MAX_INT` (`1024`) define the supported range.

### Variadics (`variadics.hpp`)

| Macro | Description | Example → Result |
|---|---|---|
| `M_VA_ARGS(...)` | Forwards its arguments unchanged. | |
| `M_VA_ARGS_SIZE(...)` | Number of arguments, from `0` to `511`. | `M_VA_ARGS_SIZE(a, b, c)` → `3` |
| `M_IS_EMPTY(...)` | `1` if the argument list is empty, otherwise `0`. | `M_IS_EMPTY()` → `1` |

### Tuples (`tuple.hpp`)

A tuple is a parenthesized argument list, such as `(a, b, c)`.

| Macro | Description |
|---|---|
| `M_TUPLE(...)` | Builds a tuple from its arguments. |
| `M_TUPLE_REM(...)` | Removes the enclosing parentheses. |
| `M_TUPLE_SIZE(t)` | Number of elements. |
| `M_TUPLE_EMPTY(t)` | `1` if the tuple is empty. |
| `M_TUPLE_ELEMENT(t, i)` | Element at index `i` (supports indices `0`–`256`). |
| `M_TUPLE_HEAD(t)` / `M_TUPLE_TAIL(t)` | First element / all but the first. |
| `M_TUPLE_LAST(t)` | Last element. |
| `M_TUPLE_POP(t)` | All elements but the last. |
| `M_TUPLE_PUSH(t, ...)` | Appends elements. |
| `M_TUPLE_PUSH_FRONT(t, ...)` | Prepends elements. |
| `M_TUPLE_FOREACH(t, macro)` | Calls `macro(item)` for every element of `t`. |

## How it works

The preprocessor expands a macro only once per scan and never expands a macro inside its own definition. `macrosplosion` relies on three standard techniques to get around this:

1. **Deferral** (`M_DEFER`, `M_OBSTRUCT`): a macro name is separated from its argument list by an empty macro, so expansion is postponed to a later scan.
2. **Recursive rescanning** (`M_EVAL`): the token stream is rescanned repeatedly, up to 1024 times, so deferred macros get a chance to expand and "recurse".
3. **Lookup tables**: arithmetic and indexing are implemented with pre-generated `#define` tables (`_M_INC_n`, `_M_DEC_n`, `_M_TUPLE_ELEM_n`), which is why numeric ranges are bounded.

Conditionals work by pasting a condition onto a macro prefix (for example `_M_IFF_0` / `_M_IFF_1`), and empty-argument detection uses comma probing on four variants of the input.

## Limitations

- **Numeric range.** `M_INC` and `M_DEC` are defined for `1`–`1024` only. `M_INC(0)` and `M_DEC(0)` are not defined, which also affects `M_ADD` when its second operand is `0`.
- **Recursion depth.** `M_EVAL` performs at most 1024 rescans, which bounds the depth of `M_REPEAT`, `M_FOREACH`, `M_ADD`, and `M_SUB`.
- **Argument count.** `M_VA_ARGS_SIZE` supports up to 511 arguments; `M_TUPLE_ELEMENT` supports indices up to 256.
- **Compiler limits.** Heavy use of `M_EVAL` can slow preprocessing and may hit implementation limits on some compilers.
- **Debugging.** Use `make preproc` to inspect the expanded output (see below).

## Project structure

```
macrosplosion/
├── includes/
│   ├── macrosplosion.hpp            # Single public entry point
│   └── macrosplosion/
│       ├── library.hpp              # Aggregates all modules
│       ├── basics.hpp               # Control flow, logic, EVAL, REPEAT, FOREACH
│       ├── variadics.hpp            # Argument counting and emptiness detection
│       ├── tuple.hpp                # Tuple operations
│       └── arithmetics/
│           ├── increments.hpp       # _M_INC_n lookup table
│           ├── decrements.hpp       # _M_DEC_n lookup table
│           └── operations.hpp       # M_INC, M_DEC, M_ADD, M_SUB
├── main.cpp                         # Demo / sandbox
├── Makefile                         # Build system for the demo
├── gen.sh                           # Helper to generate comma-separated sequences
├── LICENSE
└── .gitignore
```

## Building the demo

The repository includes a small demo program, `main.cpp`, built with `-O3 -Wall -Wextra -Werror -std=c++98`.

```sh
make            # build the ./test executable
./test          # run it
```

| Target | Description |
|---|---|
| `make` / `make all` | Build the demo. |
| `make preproc` | Write preprocessed output to `obj/*.i` to inspect macro expansion. |
| `make clean` | Remove object files. |
| `make fclean` | Remove object files and the executable. |
| `make re` | Full rebuild. |
| `make VERBOSE=1` | Show the full compiler commands. |

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.

Copyright (c) 2026 Furia25
