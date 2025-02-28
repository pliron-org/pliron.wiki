# Declarative Syntax Specification

## Introduction
To print and parse the IR, `pliron` provides the `Printable` and `Parsable` traits,
which can be implemented on `Op`, `Type` and `Attribute` objects, and even on general
Rust types.

However manually implementing these traits could be boring or cumbersome. MLIR solves
this problem via [ODS](https://mlir.llvm.org/docs/DefiningDialects/Operations/),
allowing specification in a table-driven manner, using LLVM's
[TableGen](https://llvm.org/docs/TableGen/index.html).

Rather than implementing a separate tool, `pliron` chooses to take advantage of
Rust's powerful procedural macros. This article describes the current capabilities
for deriving the format of different IR entities via the `#[format]` macro.

## Rust `struct`s and tuples.
With the assumption that every field of a struct (or a tuple) already has
traits `Printable` and `Parsable` implemented, the `#[format]` macro
can be used on a Rust `struct` to automatically derive `Printable` and
`Parsable` for it.

```Rust
#[format]
struct U64Wrapper {
    a: u64
}
```

For an instance of this with `a : 42`, the derived (generated) printer prints
`{a=42}`.

While one can look at the generated printer and parser using
[cargo-expand](https://github.com/dtolnay/cargo-expand), this one time,
I provide the expansions below:

<details>
  <summary>Generated `Printable` and `Parsable` for `U64Wrapper` </summary>

```Rust
  impl ::pliron::printable::Printable for U64Wrapper {
    fn fmt(
        &self,
        ctx: &::pliron::context::Context,
        state: &::pliron::printable::State,
        fmt: &mut ::std::fmt::Formatter<'_>,
    ) -> ::std::fmt::Result {
        ::pliron::printable::Printable::fmt(&"{", ctx, state, fmt)?;
        ::pliron::printable::Printable::fmt(&"a", ctx, state, fmt)?;
        ::pliron::printable::Printable::fmt(&"=", ctx, state, fmt)?;
        ::pliron::printable::Printable::fmt(&self.a, ctx, state, fmt)?;
        ::pliron::printable::Printable::fmt(&"}", ctx, state, fmt)?;
        Ok(())
    }
}
impl ::pliron::parsable::Parsable for U64Wrapper {
    type Arg = ();
    type Parsed = Self;
    fn parse<'a>(
        state_stream: &mut ::pliron::parsable::StateStream<'a>,
        arg: Self::Arg,
    ) -> ::pliron::parsable::ParseResult<'a, Self::Parsed> {
        use ::pliron::parsable::IntoParseResult;
        use ::combine::Parser;
        use ::pliron::input_err;
        use ::pliron::location::Located;
        let cur_loc = state_stream.loc();
        ::pliron::irfmt::parsers::spaced(::combine::parser::char::string("{"))
            .parse_stream(state_stream)
            .into_result()?;
        ::pliron::irfmt::parsers::spaced(::combine::parser::char::string("a"))
            .parse_stream(state_stream)
            .into_result()?;
        ::pliron::irfmt::parsers::spaced(::combine::parser::char::string("="))
            .parse_stream(state_stream)
            .into_result()?;
        let a = <u64>::parser(()).parse_stream(state_stream).into_result()?.0;
        ::pliron::irfmt::parsers::spaced(::combine::parser::char::string("}"))
            .parse_stream(state_stream)
            .into_result()?;
        let final_ret_value = U64Wrapper { a };
        Ok(final_ret_value).into_parse_result()
    }
}
```
</details>

### Specifying a custom syntax
The `#[format]` macro takes a string argument to specify a custom syntax.

   1. A named variable `$name` specifies a named struct field.
   2. An unnamed variable `$i` specifies the i'th field of a tuple struct.
   3. Literals are enclosed with backticks (`` ` ``).

Example:
```Rust
#[format("$upper `/` $lower")]
struct IntDiv {
    upper: u64,
    lower: u64,
}
```

An instance of this with `upper = 42` and `lower = 7` prints `42/7`.

Struct (or tuple) fields that are `Option` or `Vec` types, with the
inner type already implementing `Printable` and `Parsable` can have
their syntax auto derived using the `opt` and `vec` directives.

For example:

```Rust
#[format("`<` opt($a) `;` vec($b, Char(`,`)) `>`")]
struct OptAndVec {
   a: Option<u64>,
   b: Vec<u64>,
}
```

Will print `"<42;1,2,3>"` when `a: Some(42)` and `b: vec![1, 2, 3]`.


## Rust `enum`s.
The `#[format]` macro can derive `Printable` and `Parsable` for `enum`s as well,
as long as all sub-elements have both `Printable` and `Parsable` derived.

For `enum`s, the `#[format]` macro does not take a custom
syntax specification argument, although another `#[format]`, with
a custom format string, can be specified for its individual variants.

```Rust
#[format]
enum Enum {
    A(TypePtr<IntegerType>),
    B { one: TypePtr<IntegerType>, two: IntWrapper },

    C,
    #[format("`<` $upper `/` $lower `>`")]
    Op {
        upper: u64,
        lower: u64,
    },
}
```

the printed values for each variant looks as below:
* `A(builtin.int <si64>)`
* `B{one=builtin.int <si64>,two={inner=builtin.int <si64>}}`
* `C`
* `Op<42/7>`

## `Attribute`s and `Type`s
Since `pliron`'s `Attribute`s and `Type`s are Rust types (`struct`s and `enums`)
implementing their respective traits, specifying a format for these is same
as that for general Rust types described above, except that the
`format_attribute` and `format_type` macros are used instead.

Examples: an attribute and a type, with the format specified.

```Rust

#[def_attribute("test.my_attr")]
#[format_attribute("`<` $ty `>`")]
#[derive(PartialEq, Clone, Debug)]
struct MyAttr {
    ty: Ptr<TypeObj>,
}
impl_verify_succ!(MyAttr);
```

and

```Rust
#[def_type("llvm.array")]
#[derive(Hash, PartialEq, Eq, Debug)]
#[format_type("`[` $size `x` $elem `]`")]
pub struct ArrayType {
    elem: Ptr<TypeObj>,
    size: u64,
}
```

## `Op`s
`Op`s are Rust `struct`s with just one field, a `Ptr` to the underlying
`Operation`. Instead, semantics of `Op`s are based on the underlying
`Operation`'s result types, operands, regions and attributes. So the custom
syntax rules for `Op`s are different.

Only those syntax in which results appear before the opid are supported:

    res1, ... = opid ...

The format string specifies what comes after the opid.

   1. A named variable $name specifies a named attribute of the operation.
   2. An unnamed variable $i specifies `operands[i]`, except when inside some
   directives.
   3. The "type" directive specifies that a type must be parsed. It takes one
   argument,
      which is an unnamed variable `$i` with `i` specifying `result[i]`.
   4. The "region" directive specifies that a region must be parsed. It takes
   one argument, which is an unnamed variable `$i` with `i` specifying
   `region[i]`.
   5. The "attr" directive can be used to specify attribute on an `Op` when the attribute's
      rust type is fixed at compile time. It takes two arguments, the first is the attribute name
      and the second is the concrete rust type of the attribute. This second argument can be a
      named variable `$Name` (with `Name` being in scope) or a literal string denoting the path
      to a rust type (e.g. `` `::pliron::builtin::attributes::IntegerAttr` ``).
      The advantage over specifying the attribute as a named variable is that the attribute-id
      is not a part of the syntax here, allowing it to be more succinct.
   6. All available `#[format_op]` directives are [documented](https://docs.rs/pliron-derive/latest/pliron_derive/attr.format_op.html).

Examples:

```Rust
#[format_op("`:` type($0)")]
#[def_op("test.one_result_zero_operands")]
#[derive_op_interface_impl(ZeroOpdInterface, OneResultInterface)]
struct OneResultZeroOperandsOp {}
impl_verify_succ!(OneResultZeroOperandsOp);
```

This looks like `res0 = test.one_result_zero_operands : builtin.int <si64>;`

```Rust
#[format_op("$0 `:` type($0)")]
#[def_op("test.one_result_one_operand")]
#[derive_op_interface_impl(OneOpdInterface, OneResultInterface)]
struct OneResultOneOperandOp {}
impl_verify_succ!(OneResultOneOperandOp);
```

This looks like `res1 = test.one_result_one_operand res0 : builtin.int <si64>;`

*Note*:
  1. `pliron` also supports a [canonical (predefined) syntax](https://docs.rs/pliron/latest/pliron/macro.impl_canonical_syntax.html)
 for `Op`s that can be specified, instead of via the above detailed methods. 
  2. Lastly, For `Op`s with a complex syntax that cannot be expressed by the `#[format_op]`
macro, and when the canonical syntax isn't pretty enough, one may manually implement
`Printable` and `Parsable` for such `Op`s.