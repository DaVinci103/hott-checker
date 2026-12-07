# HoTT Checker
A proof checker based on homotopy type theory.

Currently, there is nothing here. In this read me, I will explain how this proof checker is intended to work.

Each top-level statement is either a type definition, term declaration or term definition. There are different kinds of type definitions but only one kind of term declaration and one kind of term definition.

A term declaration has the form
```
<variable> :: <type>
```
where `<variable>` is a term symbol and `<type>` is a type expression. This declares `<variable>` as a variable of type `<type>`. For example:
```
x :: T
```
Declares `x` to be of type `T`.

A term definition has the form
```
<variable> := <expression>
```
where `<variable>` is a term symbol and `<expression>` is a term expression. A variable must be declared before it can be defined and the type of `<expression>` must match the declared type for `<variable>`. For example:
```
x := y
```
Defines `x` to be `y`.

## Function Types
There are two kinds of function types: dependent and non-dependent. The non-dependent function type is a special case of the dependent function type.

An expression for a dependent function type has the form `(<variable> : <type1>) -> <type2>`. Here, `<variable>` is a term symbol, `<type1>` is a valid type expression in the outer context and `<type2>` is a valid type expression in the the outer context augmented by the declaration `<variable> : <type1>`. If `<variable>` does not occur as a free variable in the expression `<type2>` then we call `(<variable> : <type1>) -> <type2>` a non-dependent function type. In this case we may write `<type1> -> <type2>`. The parenthesis in `(<variable : type1>) -> <type2>` are needed as `->` binds stronger than `:`. The operator `->` is right-associative, meaning that `<type1> -> <type2> -> <type3>` is equivalent to `<type1> -> (<type2> -> <type3>)`

An expression for a dependent function has the form `<variable> : <type1> => <expression>`. Here, `<variable>` is a term symbol, `<type1>` is a valid type expression in the outer context and `<expression>` is a valid term expression in the outer context augmented by the declaration `<variable> : <type1>`. The type of `<variable> : <type1> => <expression>` is `(<variable> : <type1>) -> <type2>` where `<type2>` is the type of `<expression>`. If the term symbol `<variable>` does not occur as a free variable in `<expression>` it may be replaced with `_` in `<variable> : <type1> => <expression>`.

For example:
```
id_T :: T -> T
id_T := x : T => x
```
Declares and defines the symbol `id_T` to be a function from type `T` to type `T` mapping each element to itself.

If `<function>` is a term expression of type `(<variable> : <type1>) -> <type2>` and `<argument>` is a term expression of type `<type1>` then `<function> <argument>` is a term expression of type `<type2>[<variable>:=<argument>]` called the function application of `<function>` to `<argument>`. Here, `<type2>[<variable>:=<argument>]` denotes `<type2>` with every free instance of `<variable>` replaced with `<argument>`. Function application is right-associative, meaning that `<function> <argument1> <argument2>` is equivalent to `(<function> <argument1>) <argument2>`.

If a term symbol has been declared to have a function type, then instead of writing
```
<function> := <variable> : <type> => <expression>
```
we may write `<variable>` on the left of `:=` mimicking the notation for argument application:
```
<function> <variable> := <expression>
```
This may be done with multiple variables as well.

For example,
```
Kestrel :: T -> U -> T
Kestrel x y := x

Kite :: T -> U -> U
Kite x y := y

Cardinal :: (T -> U -> V) -> U -> T -> V
Cardinal f x y := f y x
```
Declares and defines the symbols `Kestrel` and `Kite` to be functions that return the first and second argument respectively and defines `Cardinal` to be a function accepting three arguments, the first of which is a function, and applies that function to the two other arguments in reverse order.

## Inductive Types
WIP

## Struct Types
WIP

## Universes
WIP

## Namespaces
WIP
