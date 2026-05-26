---
title: "Carlang"
date: 2026-05-26T00:00:00Z
---

# Building Carlang: Turning Dota 2 Invoker into a Programming Language

I have played Dota since the Warcraft 3 custom map days, and Invoker always felt different from every other hero. Most heroes give you fixed abilities. Invoker gives you three spell components and asks you to combine them into the right spell before you cast.

To be clear, Carlang is based on the Dota 2 version of Invoker: Quas, Wex, Exort, Invoke, and ten spells. It is not based on the old Dota 1-era Invoker, the pre-6.18 wizard with 27 abilities and the energy of a piano exam during a house fire. That version deserves its own language, its own doctoral program, and possibly medical supervision.

Modern Invoker already has enough going on.

The mechanic feels like programming. You hold state. You combine inputs. You resolve an operation. You execute from a limited slot. In a fast fight, a missed invocation is not flavour. It is a runtime error with particle effects.

That idea became Carlang.

Carlang is a small stack-based programming language written in Go. It uses Dota 2 Invoker's spell system as its syntax model. Programs use `Q`, `W`, and `E` for Quas, Wex, and Exort. `R` invokes a spell. `D` and `F` cast from the two spell slots. Square brackets define deferred blocks.

The core language has no string literals, no typed integer literals, and no named print function. To print the letter `H`, the program builds `72` on the stack, then casts Sun Strike to print that value as an ASCII character.

A normal language prints text. Carlang makes you earn it.

## The instruction set

Each three-orb recipe maps to one stack operation.

```txt
QQQ -> Cold Snap        -> push 1
QQW -> Ghost Walk       -> drop
QQE -> Ice Wall         -> duplicate
QWW -> Tornado          -> swap
WWW -> EMP              -> subtract
WWE -> Alacrity         -> add
WEE -> Chaos Meteor     -> multiply
EEE -> Sun Strike       -> print ASCII character
QEE -> Forge Spirit     -> duplicate block
QWE -> Deafening Blast  -> conditional branch
```

Recipe order does not matter during invocation. `QWE`, `WEQ`, and `EQW` all resolve to Deafening Blast. The `spell` package owns that normalization, so the parser and evaluator do not carry Dota-specific ordering rules.

That boundary keeps the implementation simple. The lexer reads tokens. The parser builds syntax. The spell package resolves recipes. The evaluator and compiler execute language semantics. Each package does one job, which is already more discipline than most pub games can promise.

## Combos make the language usable

Raw Carlang is painful on purpose.

This pushes `1`:

```carl
QQQ R D
```

This duplicates the top stack value:

```carl
QQE R D
```

This adds the top two values:

```carl
WWE R D
```

A real program needs shorthand, because nobody should write raw Invoker combos forever unless they are climbing MMR in 2013 or trying to upset their wrists. Carlang supports named combos. A block followed by a Q/W/E sequence and `R` stores that block under the sequence.

```carl
[ WWE R D ] QQ R
```

That line defines `QQ` as an add routine. After that, the program can write `QQ` instead of `WWE R D`.

The Hello World example uses this mechanism to define addition, printing, doubling, and powers of two. Then it builds each ASCII value from those pieces.

For example, `H` is `72`, or `64 + 8`:

```carl
QEW QQW QQ EQE
```

In that line, `QEW` builds `64`, `QQW` builds `8`, `QQ` adds them, and `EQE` prints the result as a character.

It is a terrible way to write text. It is a useful way to test a runtime. Both things can be true.

## The runtime model

Carlang uses four runtime structures.

The mana stack stores integers. The grimoire stack stores deferred blocks. The spellbook stores the two invoked spell slots, `D` and `F`. The tome stores named combos.

```go
type VM struct {
    Mana      []int
    Grimoire  []Block
    Spellbook [2]Spell
    Tome      map[string]Block
    Output    strings.Builder
}
```

That model gives the language its Invoker shape. A program does not call an operation directly. It prepares a recipe, invokes a spell, and casts from a slot. New invocations push older spells from `D` to `F`; the oldest spell falls off.

In other words, the runtime lets you mismanage state just like the hero does. This felt important for authenticity.

The interpreter preserves that model directly.

## The interpreter path

The first execution path is a tree-walking interpreter.

```txt
source -> lexer -> parser -> AST -> evaluator -> output
```

Thorsten Ball's [Writing An Interpreter In Go](https://interpreterbook.com/) follows that same path for the Monkey language: start from zero lines of code, build tokens, build the lexer, build the parser and AST, then evaluate the program. Carlang follows that structure but replaces normal syntax with Invoker-style spell preparation.

The lexer turns source text into tokens. The parser builds an AST from those tokens. The evaluator walks the AST and mutates the runtime state.

This path keeps the language easy to inspect. If a program behaves strangely, the interpreter can show the mana stack, grimoire stack, spellbook, and tome after each step.

A line like this looks cryptic:

```carl
QEW QQW QQ EQE
```

The runtime view makes it plain:

```txt
push 64
push 8
add
print char 72
```

The interpreter makes the joke debuggable. That matters, because the joke contains a surprising amount of state.

## The compiler and VM path

The second execution path compiles supported Carlang programs to bytecode.

```txt
source -> lexer -> parser -> AST -> compiler -> bytecode -> VM -> output
```

Thorsten Ball's [Writing A Compiler In Go](https://compilerbook.com/) continues from the interpreter book and builds a bytecode compiler plus a stack-based virtual machine. Carlang mirrors that progression: reuse the lexer, parser, and AST, then lower supported programs into bytecode and execute them in a VM.

For example:

```carl
QQQ R D
QQE R D
WWE R D
EEE R D
```

can become:

```txt
OpPushOne
OpDup
OpAdd
OpPrintChar
```

The source keeps the Invoker syntax. The bytecode uses direct stack operations. This split gives the project two useful views of the same language: one semantic, one executable.

The bytecode VM stays small. Once the compiler lowers the program, the VM no longer needs to understand Quas, Wex, Exort, or spell recipes. It only needs to run stack instructions. The compiler handles the wizard cosplay; the VM does the work.

## Why build this?

Carlang has no practical use case. That is part of the design.

Strange constraints expose real implementation choices. A normal toy language can start with numbers, strings, variables, and `print`. Carlang removes those conveniences. It forces the runtime to earn every character.

Hello World becomes a full-system test. It exercises combo definitions, stack math, block execution, recipe resolution, ASCII output, interpretation, compilation, bytecode generation, and VM execution.

That made the project useful as a language implementation exercise. It covered the same pieces most small languages need:

```txt
lexer
parser
AST
runtime model
tree-walking evaluator
bytecode compiler
stack VM
REPL
examples
tests
```

The Dota theme made the work fun. The engineering work stayed real. The resulting language is useless in the way a Rube Goldberg machine is useless: it does the job, but only after making a point.

## What I learned

Invoker maps cleanly to a runtime.

Three components create a bounded recipe space. Invoke resolves an operation. Two spell slots limit what the program can hold. Stack operations give the language enough structure to compute values. Named combos add abstraction.

Valve designed a hero mechanic. Carlang turns that mechanic into a small programming model.

The result is useless software with a useful lesson: a language does not need practical syntax to teach practical concepts. Sometimes a strange constraint makes the system easier to understand.

Also, if you ever thought printing Hello World should require orb theory, binary decomposition, and Sun Strike, I regret to inform you that you were right.

Repository: [github.com/alvindcastro/carlang](https://github.com/alvindcastro/carlang)

## References

- [Dota 2 Invoker](https://www.dota2.com/hero/invoker)
- [Old Invoker abilities, pre-6.18](https://liquipedia.net/dota2/Invoker/Old_Abilities#Pre_6.18)
- [Writing An Interpreter In Go](https://interpreterbook.com/)
- [Writing A Compiler In Go](https://compilerbook.com/)
