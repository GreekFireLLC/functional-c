# Functional C: syntax and use

Version 1.4 · November 2026

Functional C is a small language with C syntax and two functional features on top: immutable `let`
bindings and local lambdas. This guide describes the language as it stands and how to use it. It is
the same file on the `feature/c-target` and `native-c` branches, because the language is the same on
both.

- [1. Two translators, one language](#1-two-translators-one-language)
- [2. Getting started](#2-getting-started)
- [3. The command line](#3-the-command-line)
- [4. A first program](#4-a-first-program)
- [5. Syntax](#5-syntax)
- [6. Rules the translator checks](#6-rules-the-translator-checks)
- [7. What a program does when it runs](#7-what-a-program-does-when-it-runs)
- [8. Warnings and `--strict`](#8-warnings-and---strict)
- [9. Diagnostics](#9-diagnostics)
- [10. What is not in the language](#10-what-is-not-in-the-language)
- [11. With .NET or without: what is the same](#11-with-net-or-without-what-is-the-same)

## 1. Two translators, one language

A Functional C program is a `.fc` file. A translator turns it into another language, and that
language's compiler builds the program. There are two translators:

| | .NET translator | Native translator |
| --- | --- | --- |
| Branch | [`feature/c-target`](https://github.com/GreekFireLLC/functional-c/tree/feature/c-target) | [`native-c`](https://github.com/GreekFireLLC/functional-c/tree/native-c) |
| Program | `FunctionalC.Compiler` | `fc2c` |
| Written in | C# | C17 |
| Needs | The .NET SDK | A C17 compiler |
| Writes | F# or C17 | C17 |

Both accept exactly the same language, report the same errors and warnings, and write the same C.
Section 11 says how that is checked. The one thing only the .NET translator does is write F#, which
needs .NET to build in any case.

## 2. Getting started

### Without .NET

You need a C17 compiler such as GCC or Clang. On the `native-c` branch:

```text
gcc -std=c17 -Wall -Wextra -Werror -O2 src/*.c -o fc2c
./fc2c examples/tour.fc --out tour.c
gcc -std=c17 -Wall -Wextra -Werror tour.c -o tour
./tour
```

The first command builds the translator. The second translates a program to C, the third compiles
that C, and the fourth runs it. It prints `55` and `168`.

On Windows, name the programs `fc2c.exe` and `tour.exe` and run them as `.\fc2c.exe` and `.\tour.exe`.
With GNU Make, `make` builds the translator and `make test` runs the tests.

### With .NET

You need the .NET SDK, and a C compiler if you want the C target. On the `feature/c-target` branch,
to go through F#:

```text
dotnet run --project src/FunctionalC.Compiler -- examples/tour.fc --out generated/SampleApp/Program.fs
dotnet build generated/SampleApp/SampleApp.fsproj
dotnet run --no-build --project generated/SampleApp
```

`generated/SampleApp` is a ready-made F# project whose `Program.fs` is the translator's output. To go
through C with the same translator:

```text
dotnet run --project src/FunctionalC.Compiler -- examples/tour.fc --out tour.c
gcc -std=c17 -Wall -Wextra -Werror tour.c -o tour
./tour
```

All three routes print the same two numbers.

## 3. The command line

```text
fc2c                 <input.fc> --out <output.c>            [--target c]        [--strict]
FunctionalC.Compiler <input.fc> --out <output.fs|output.c>  [--target fsharp|c] [--strict]
```

| Option | Meaning |
| --- | --- |
| `--out <file>` | Where to write the translation. Required. |
| `--target c` | Write C17. |
| `--target fsharp` | Write F#. Only the .NET translator has this target; `fc2c` refuses it with exit code 2. |
| `--strict` | Turn the warnings of section 8 into errors. |
| `--help` | Describe the options. |

Without `--target`, the .NET translator writes C when the output name ends in `.c` and F# otherwise.
`fc2c` always writes C. So `prog.fc --out prog.c`, with or without `--target c` and `--strict`, means
the same thing to both.

| Exit code | Meaning |
| --- | --- |
| 0 | Translated. Warnings, if there are any, go to standard error. |
| 1 | The source has errors. They go to standard error. |
| 2 | Bad command line |
| 3 | The input could not be read, or the output could not be written |

The output file is written only after the whole program has been checked. The translator writes a
temporary file beside the target and renames it over the target, so a failed or interrupted
translation leaves an existing output file as it was.

## 4. A first program

```c
// Immutable bindings, lambdas and recursion...
int sumSquares(int n)
{
    let square = (int x) => x * x;
    return n <= 0 ? 0 : square(n) + sumSquares(n - 1);
}

// ...and C's variables, if and loops.
bool isPrime(int n)
{
    if (n < 2) return false;
    for (int d = 2; d * d <= n; d++) {
        if (n % d == 0) return false;
    }
    return true;
}

int main()
{
    print(sumSquares(5));          // 55
    int count = 0;
    for (int n = 2; n < 1000; n++) {
        if (isPrime(n)) count++;
    }
    print(count);                  // 168
    return 0;
}
```

This is `examples/tour.fc`. A program is a list of functions. One of them is `int main()`, and the
value it returns is the exit code of the program. `print` writes one integer and a newline.

There are 14 complete programs in `examples/`. Each ends with the output it must produce, in `//! out:`
lines.

## 5. Syntax

### Program

A source file contains function definitions and nothing else: no global variables, no prototypes, no
`#include`. Exactly one function is `int main()`, with no parameters.

Comments are `// to the end of the line` and `/* between the marks */`. Block comments do not nest.

Names are made of ASCII letters, digits and `_`, and do not start with a digit. `let` and `print` are
reserved, in addition to the keywords used below.

### Types

| Type | Meaning | Also spelled |
| --- | --- | --- |
| `int` | Signed, 32 bits | `signed`, `signed int` |
| `bool` | `true` or `false` | `_Bool` |
| `char` | Signed, 8 bits, -128 to 127 | `signed char` |
| `unsigned char` | Unsigned, 8 bits, 0 to 255 | |

### Literals

| Literal | Examples | Notes |
| --- | --- | --- |
| Integer | `0`, `42`, `2147483647` | Decimal only. `-2147483648` is accepted with the minus directly before the digits. |
| Boolean | `true`, `false` | |
| Character | `'a'`, `'\n'`, `'\0'` | An `int`, as in C: `'a'` is 97. One printable ASCII character or one of `\n \t \r \0 \a \b \f \v \\ \' \" \?`. |

Hexadecimal and octal numbers, a leading zero, suffixes such as `10L`, floating-point numbers and
strings are rejected.

### Functions

```c
int gcd(int a, int b)
{
    while (b) {
        let r = a % b;
        a = b;
        b = r;
    }
    return a;
}
```

The return type and every parameter type are written out. A function may call itself and any function
defined above it. Parameters are local copies that may be assigned, as in C.

### `let` bindings

```c
let limit = n * 2;
let isSmall = n < 10;
```

`let name = expression;` gives a value a name. The type is taken from the expression, and the name can
never be assigned afterwards.

### Variables

```c
int total = 0;
bool done = false, seen = true;
char letter = 'a';
int count;              // starts at 0
```

Variables are declared as in C, one or several to a statement. A variable without an initial value
starts at 0, or `false` for a `bool`.

### Assignment

```c
x = e;
x += e;   x -= e;   x *= e;   x /= e;   x %= e;
x++;      ++x;      x--;      --x;
```

These are statements. They cannot be used inside an expression, so `y = x++;` and
`while ((c = next()) != 0)` are rejected.

### Lambdas

```c
int clampedSquares(int low, int high)
{
    let clamp = (int x) => x < low ? low : x > high ? high : x;
    let square = (int x) => x * x;
    let clampedSquare = (int x) => clamp(square(x));
    return clampedSquare(3) + clampedSquare(12);
}
```

A lambda is a parameter list, `=>` and one expression: `(int x) => x * x`, `(int a, bool b) => ...`,
`() => 42`. It is always the whole right-hand side of a `let`, and it is called by that name.

A lambda can use the values around it: `let` bindings, and parameters and variables that are never
assigned. It can call lambdas defined before it and the function it is in.

### Expressions

From the tightest binding to the loosest, as in C:

| Level | Operators | Associativity |
| --- | --- | --- |
| 1 | call `f(a, b)` | |
| 2 | unary `-`, `!`, cast `(type) x` | right |
| 3 | `*` `/` `%` | left |
| 4 | `+` `-` | left |
| 5 | `<` `<=` `>` `>=` | left |
| 6 | `==` `!=` | left |
| 7 | `&&` | left |
| 8 | `\|\|` | left |
| 9 | `? :` | right |

Parentheses group. There are no bitwise or shift operators and no comma operator.

### Conversions

Every type converts to every other without a cast, by C's rules:

- **A number as a condition.** `if (n)`, `while (1)`, `!n` and `a && b` accept numbers. A number is
  true when it is not 0.
- **A `bool` as a number.** It counts as 1 or 0: `int found = a < b;`, `count += x > 0;`.
- **A number stored in a `bool`.** It becomes `true` when it is not 0: `bool b = 256;` is true.
- **Promotion.** In arithmetic and in `<` `<=` `>` `>=`, a `char`, `unsigned char` or `bool` is
  converted to `int` first, so `c + 1000` does not wrap when `c` is a `char`.
- **Storing in a `char`.** The low 8 bits are kept: `char c = 200;` stores -56,
  `unsigned char u = 300;` stores 44, and `unsigned char u = -1;` stores 255.
- **Casts.** `(char) n`, `(unsigned char) n`, `(bool) n` and `(int) flag` are the same conversions
  written out. A cast binds like unary minus, so `(char) n + 200` converts only `n`.
- **`==` and `!=`.** Two values of the same type are compared directly. Otherwise both are promoted
  to `int`, so `n == true` means `n == 1`. Write `if (n)` instead.
- **`?:`.** Both branches have the same type, or both are promoted to `int`.

The compound assignments and `++`/`--` work on `int`, `char` and `unsigned char` variables. On a
`char` they compute in `int` and keep the low 8 bits, so `c++` on a `char` holding 127 gives -128.
They are rejected on a `bool` variable.

### Statements

| Statement | Form |
| --- | --- |
| Block | `{ ... }`, with its own scope |
| `if` | `if (c) stmt`, `if (c) stmt else stmt`, `else if` chains. An `else` belongs to the nearest `if`. |
| `while` | `while (c) stmt` |
| `do` | `do stmt while (c);` |
| `for` | `for (init; cond; update) stmt` |
| Jumps | `break;` and `continue;` for the innermost loop; `return expr;` anywhere |
| Call | `f(x);` runs the call and discards the result |
| `print` | `print(expr);` |
| Empty | `;` |

Braces around a single statement are optional. In a `for`, the first part can declare variables
(`int i = 0, j = 10`) or assign, the last part can hold several assignments separated by commas, and
any part can be empty: `for (;;)` loops for ever.

`print` takes one value, promotes it to `int`, and writes it in decimal followed by one `\n` on every
operating system. `print(true)` writes 1 and `print('a')` writes 97. It produces no value, so it is a
statement only. It is the only input or output in the language.

## 6. Rules the translator checks

### Scope

- Each block, `if` branch and loop body has its own scope. A variable declared in a `for` header
  belongs to that loop.
- A name may not be declared twice, and may not shadow a visible name: an outer variable, a parameter,
  a function, or `print`. Blocks that sit side by side may reuse a name, so two loops in a row can
  both use `int i`.
- A name cannot be used in its own initializer.

### What can change

- A `let` binding, a lambda, a lambda's parameter and a function can never be assigned.
- A typed variable and a function parameter can.
- A lambda cannot use a variable that is assigned anywhere in the function. Copy the value first:

  ```c
  for (int i = 1; i <= 3; i++) {
      let now = i;
      let cube = () => now * now * now;
      print(cube());
  }
  ```

### Order and placement

- A function is defined before it is used. Forward references and mutual recursion are rejected.
- A lambda appears only as the initializer of a `let`. Functions and lambdas are not values: they
  cannot be passed, returned or stored.
- A lambda cannot call itself. It can call the function it is in.
- A call passes exactly as many arguments as there are parameters.
- `break` and `continue` appear only inside a loop.

### Reaching the end, and code that cannot run

- A function that can reach its closing brace without a `return` returns 0 there, or `false`, and the
  translator gives warning FC3005. `main` is the exception, as in C: reaching its end returns 0
  without a warning.
- A statement that can never run, such as one after a `return` or after `while (true)` without a
  `break`, gets warning FC3016 and is left out of the output. It is still checked. Only a literal
  counts as always true: `while (1)` does, `while (2 > 1)` does not.

## 7. What a program does when it runs

C leaves a number of things undefined or up to the compiler. Functional C picks one behavior for
each, and both targets keep it.

| Case | Result |
| --- | --- |
| Order of evaluation | Operands and call arguments are evaluated from left to right. |
| `&&`, `\|\|`, `?:` | `&&` and `\|\|` stop as soon as the answer is known; `?:` evaluates only the branch it selects. |
| Overflow in `+`, `-`, `*`, unary `-` | Wraps at 32 bits: `2147483647 + 1` is `-2147483648`. |
| `/` | Truncates toward zero: `-7 / 2` is `-3`. |
| `%` | Takes the sign of the left operand: `-7 % 2` is `-1`. |
| `char` | Signed, 8 bits. |
| A loop condition | Evaluated once before each pass, and not again after a `break` or `return`. |
| `continue` | In a `for` loop the update still runs; in a `do` loop it goes to the condition. |

Two runtime errors end the program: dividing by zero with `/` or `%`, and `-2147483648 / -1` or
`-2147483648 % -1`, whose result does not fit in an `int`. The value computed is never wrong, but the
way the program stops depends on the target:

| Target | Division by zero | `-2147483648 / -1` |
| --- | --- | --- |
| C17 | Writes `FunctionalC runtime error: division by zero` to standard error; exit code 1 | Writes `FunctionalC runtime error: arithmetic overflow in division` (or `in remainder`); exit code 1 |
| F# | Unhandled `System.DivideByZeroException` | Unhandled `System.OverflowException` |

The language has no way to catch either.

Deep recursion uses the stack of the target, so a recursion a hundred thousand calls deep can
overflow it. Loops do not use stack: a loop of a million passes is fine.

On Linux and macOS the shell sees only the low 8 bits of the value `main` returns.

## 8. Warnings and `--strict`

C accepts some things a careful programmer avoids. By default Functional C follows C. With `--strict`
it refuses them.

| In the source | Default | With `--strict` |
| --- | --- | --- |
| A number stored in, passed as or returned as a `bool` (`bool done = 1;`) | Converted: true when it is not 0 | Error FC3007 |
| A statement that can never run | Warning FC3016; the statement is left out | Error FC3016 |
| A function that can reach its end without a `return` | Warning FC3005, except for `main`; it returns 0 or `false` | Error FC3005, for `main` too |
| A variable declared without a value (`int x;`) | Starts at 0 or `false` | Error FC2002 |

Casts, the `char` types, a `bool` used as a number and a number used as a condition work in both
modes.

## 9. Diagnostics

Errors and warnings have the form `file(line,column): error CODE: message`:

```text
tests/cases/reject/immutable_reassign.fc(4,5): error FC3002: cannot assign to 'x': 'let' bindings are immutable ('x' was bound at 3:9); declare it as 'int x = ...;' if it needs to change
```

A warning has the word `warning` in place of `error` and does not stop the translation. A tab counts
as one column. The translator stops at the first error in the spelling or the grammar of the program
(FC1xxx, FC2xxx) and otherwise reports everything it finds, in source order.

| Code | Meaning |
| --- | --- |
| FC0001, FC0002 | The input file cannot be read; the output file cannot be written |
| FC1001–FC1005 | Unexpected character, unterminated comment, integer out of range, invalid literal, unsupported C token such as `#`, `[`, `&` or `->` |
| FC2001 | Syntax error: a missing `;`, `)` or `}`, an `else` without an `if`, and so on |
| FC2002 | A C feature that is not supported: pointers, `switch`, `goto`, `void`, `unsigned int`, assignment or `++` inside an expression. With `--strict`, also a variable without an initial value. |
| FC3001 | Unknown name |
| FC3002 | Assignment to a `let` binding, a lambda, a lambda parameter or a function |
| FC3003 | A name declared twice, or shadowing |
| FC3004 | Forward reference or mutual recursion |
| FC3005 | A function can reach its end without returning. A warning; an error with `--strict`. |
| FC3006 | `main` is missing, defined twice, not `int`, or has parameters |
| FC3007 | `+=` or `++` on a `bool` variable. With `--strict`, also a number stored in a `bool`. |
| FC3008 | Wrong number of arguments |
| FC3009, FC3010 | A function used as a value; a value called as a function |
| FC3011 | An expression used as a statement that is not a call, an assignment or an increment |
| FC3012 | `print` used as a name |
| FC3013 | `print(...)` used as a value |
| FC3014 | A lambda that is not the initializer of a `let` |
| FC3015 | A name used in its own initializer |
| FC3016 | A statement that can never run. A warning; an error with `--strict`. |
| FC3017 | A lambda that uses a variable that is assigned |
| FC3018 | `break` or `continue` outside a loop |

## 10. What is not in the language

The aim is a superset of C, and the language is not there yet. A C program that uses any of these is
rejected with a message that says so:

- Pointers, arrays, structures, unions and strings
- Floating point, and the integer types `short`, `long` and `unsigned int`
- Bitwise and shift operators, and the comma operator
- `switch`, `goto` and `void`
- Global variables and function prototypes
- Headers and the preprocessor
- Assignment, `++` and `--` inside an expression
- Any input, and any output other than `print`

And on the functional side:

- Functions and lambdas as values that can be passed or returned
- A lambda that calls itself, or that captures a variable that changes
- Shadowing

`let` is a keyword, so a C program that uses `let` as a name is rejected as well.

## 11. With .NET or without: what is the same

| | .NET translator | `fc2c` |
| --- | --- | --- |
| The language of sections 5 to 8 | Yes | The same |
| Errors and warnings: code, position and wording | Yes | The same |
| `--strict` | Yes | The same |
| `--out`, `--target c`, `--help` | Yes | The same |
| Exit codes 0 to 3 | Yes | The same |
| Output written only on success, and in one step | Yes | The same |
| The C17 it writes | Yes | The same, apart from its name in the first comment |
| F# output (`--target fsharp`) | Yes | No |

This is checked, not assumed. Every program in `examples/`, `tests/cases/run/` and
`tests/cases/reject/` was translated by both translators, once normally and once with `--strict`.
That is 122 programs and 244 translations. In every one the two translators gave the same exit code
and the same messages, character for character, and wrote the same C apart from the tool's name in
the comment at the top. The only wording that differs is on the command line: the messages that name
the F# target, and the operating system's own description of a file that cannot be read or written.

Each translator also has its own test suite, which builds and runs every generated program and
compares its output with an answer worked out separately. The .NET suite runs each program through
both F# and C.
