# HoTT Checker
A proof checker based on homotopy type theory.

Currently, there is nothing here. In this read me, I will explain how this proof checker is intended to work.

Each top-level statement is either a type definition, term declaration or term definition. There are different kinds of type definitions but only one kind of term declaration and one kind of term definition.

A term declaration has the form
```
<var> :: <type>
```
where `<var>` is a term symbol and `<type>` is a type expression. This declares `<var>` as a variable of type `<type>`. For example:
```
x :: T
```
Declares `x` to be of type `T`.

A term definition has the form
```
<var> := <expr>
```
where `<var>` is a term symbol and `<expr>` is a term expression. A variable must be declared before it can be defined and the type of `<expr>` must match the declared type for `<var>`. For example:
```
x := y
```
Defines `x` to be `y`.

# Types
If `<expr1>` and `<expr2>` are expressions and `<symb>` is any symbol then `<expr1>[<var>:=<expr2>]` denotes the expression `<expr1>` with every free instance of `<symb>` replaced with `<expr2>`.

## Function Types
There are two kinds of function types: dependent and non-dependent. The non-dependent function type is a special case of the dependent function type.

### Construction
An expression for a dependent function type has the form `(<var> : <type1>) -> <type2>` where:

- `<var>` is a term symbol
- `<type1>` is a valid type expression in the outer context
- `<type2>` is a valid type expression in the outer context augmented by `<var> : <type1>`

If `<var>` does not occur freely in the expression `<type2>` then we call `(<var> : <type1>) -> <type2>` a non-dependent function type. In this case, we may write `<type1> -> <type2>`.

The parenthesis in `(<var> : <type1>) -> <type2>` are needed as `->` binds stronger than `:`. The operator `->` is right-associative, meaning that `<type1> -> <type2> -> <type3>` is equivalent to `<type1> -> (<type2> -> <type3>)`.

### Introduction
An expression for a dependent function of type `(<var1> : <type1>) -> <type2>` has the form `<var2> : <type1> => <expr>` where:

- `<var2>` is a term symbol
- `<expr>` is a valid term expression of type `<type2>[<var1>:=<var2>]` in the outer context augmented by `<var2> : <type1>`

`<var2> => <expr>` is equivalent to `<var2> : <type1> => <expr>`.

The operator `=>` is right-associative, meaning that `<var1> : <type1> => <var2> : <type2> => <expr>` is equivalent to `<var1> : <type1> => (<var2> : <type2> => <expr>)`.

### Elimination
An expression for function application has the form `<fun> <arg>` where:

- `<fun>` is a term expression of type `(<var> : <type1>) -> <type2>`
- `<arg>` is a term expression of type `<type1>`

The type of `<fun> <arg>` is `<type2>[<var>:=<arg>]`.

Function application is left-associative, meaning that `<fun> <arg1> <arg2>` is equivalent to `(<fun> <arg1>) <arg2>`.

### Reduction
An expression of the form `(<var> : <type1> => <expr>) <arg>` reduces to `<expr>[<var>:=<arg>]`.

### Miscellaneous
If a term symbol `<fun>` has been declared to have a function type `(<var> : <type1>) -> <type2>`, then instead of writing
```
<fun> := <var> : <type1> => <expr>
```
in its definition, we may write
```
<fun> <var> := <expr>
```
mimicking the notation for function application. This may be repeated with multiple parameters.

### Example
```
type S, T, U

Idiot :: T -> T
Idiot := x : T => x

Kestrel :: T -> U -> T
Kestrel := x => y => x

Bluebird :: (T -> U) -> (S -> T) -> S -> U
Bluebird g f x := g (f x)
```

## Pair Types
There are two kinds of pair types: dependent and non-dependent. The non-dependent pair type is a special case of the dependent pair type.

### Construction
An expression for a dependent pair type has the form `(<var> : <type1>, <type2>)` where:

- `<var>` is a term symbol
- `<type1>` is a valid type expression in the outer context
- `<type2>` is a valid type expression in the outer context augmented by `<var> : <type1>`

If `<var>` does not occur freely in the expression `<type2>` then we call `(<var> : <type1>, <type2>)` a non-dependent pair type. In this case, we may write `(<type1>, <type2>)`.

The dependent pair type construction is right-associative, meaning that `(<var1> : <type1>, <var2> : <type2>, <type3>)` is equivalent to `(<var1> : <type1>, (<var2> : <type2>, <type3>))`.

We may write `(<var1> : <type1>, <var2> : <type2>)` or `(<type1>, <var2> : <type2>)`. In this case, `<var2>` is ignored.

### Introduction
An expression for a dependent pair of type `(<var1> : <type1>, <type2>)` has the form `(<arg1>, <arg2>)` where:

- `<arg1>` is a valid term expression of type `<type1>` in the outer context
- `<arg2>` is a valid term expression of type `<type2>[<var1>:=<arg1>]` in the outer context

The notation for dependent pairs is right-associative, meaning that `(<arg1>, <arg2>, <arg3>)` is equivalent to `(<arg1>, (<arg2>, <arg3>))`.

### Elimination
WIP

### Reduction
WIP

### Miscellaneous
`(<var> : <type1>, <type2>) <expr>` reduces to `<type2>[<var>:=<expr>]` where:

- `<var>` is a term symbol
- `<type1>` is a valid type expression in the outer context
- `<type2>` is a valid type expression in the outer context augmented by `<var> : <type1>`
- `<expr>` is a valid term expression of type `<type1>` in the outer context

### Example
```
type S, T, U

first :: (T, U) -> T
first := p => match p : (T, U) {
  (x, y) => x
}

second :: (T, U) -> U
second := (x, y) : (T, U) => y

third_and_first :: (S, T, U) -> (U, S)
third_and_first (x, y, z) := (z, x)
```

## Inductive Types
WIP

## Struct Types
WIP

## Universes
WIP

# Namespaces
WIP
