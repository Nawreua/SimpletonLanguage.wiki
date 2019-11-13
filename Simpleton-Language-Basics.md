# Simpleton Expressions

## Basic values

There is two basic values in Simpleton : integer `[int]` and boolean, `true` or `false`.

## Flow control

The language provide a basic flow control interface with the _if ... then ... else_ expression. It syntax is relatively simple and forces the use of an _else_ expression.

```
if [exp] then [exp] else [exp] end
```

## Example

```
if true then
    1
else
    0
end
```

# Simpleton Functions

## Function definition

Declaring a function in Simpleton is rather simple : `function` function name `being` type name `takes` arguments `computes` function body as expression `end` or put in a simple line :

```
function [id] being [type-id] takes [args] computes [exp] end
```

## Function arguments

What are the functions arguments ? They can be `nothing` or they can have a name `being` a certain type. For example, the `function pow being int takes a being int and b being int`. You will then be able to use those arguments in the function body as simple expressions.

## Function call

Calling a function in Simpleton is easy, you just have to `call` the function `with` some parameters `end`. Parameters can be `nothing` or an expression `and` other parameters. Of course, parameters can be function calls.

## Example

```
function add_10_to_a_and_b being int takes a being int and b being int computes
    call add with a and call add with b and 10 end end
end
```