# pliron: Programming Languages Intermediate Representation

## Background
For the larger part of my career as a compiler engineer, I've written C++ code, initially working on the GCC compiler, and then mostly LLVM. A few years back I worked on an [interpreter](interpreter) (for a DSL) written in OCaml and went on to write a [compiler](https://github.com/Zilliqa/scilla-compiler) for the same language in OCaml, targeting LLVM. More recently, as part of my day
job, I'm now working on a [compiler](https://github.com/FuelLabs/sway) for the Sway language, written in Rust.

With that background, as a personal project, I ventured to start writing an extensible compiler framework in Rust. The design and ideas are mostly based on the [MLIR](https://mlir.llvm.org/docs/LangRef/) framework. Extensible here means that the compiler does not have a fixed set of operations (opcodes) or type system, but instead can be (almost) arbitrarily extended.

## Preview

A "hello world" IR in `pliron`, when printed, looks like this:

```mlir
builtin.module @bar {
  ^block_1v1():
    builtin.func @foo: builtin.function<() -> (builtin.int<si64>)> {
      ^entry_block_2v1():
        c0_op_3v1_res0 = test.constant builtin.integer <0x0: builtin.int<si64>>;
        test.return c0_op_3v1_res0
    }
}
```

As with MLIR, `module`, `func`, `constant` and `return` are operations, prefixed with their dialect names. This code declares a module `bar`
containing a function `foo` that returns a constant `0`.

## Motivation
