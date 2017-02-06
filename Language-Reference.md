# Data types

## Scalar types

### undef

`undef` type has a single value: `undef`.
This value usually means an undefined value, or an uninitialized variable.

### boolean

`boolean` type has two values: `true` and `false`.

### integer

`integer` values are represented as 64-bit signed integers.

### string

`string` are immutable sequence of Unicode characters.

## Container types

### list

Lists are ordered collections of elements.
Each element is addressed by its position in the list.
Element positions are 1-based.

### map

Maps are collections of key-value pairs.
Keys are unique strings within a map.

## Functions

Functions are callable expressions within their own variable scope.
Functions are first-class values, they can be assigned and returned.

# Evaluation model

## Variable scopes

Expressions are evaluated within the context of a variable scope.
A variable scope is a mapping from variable names to values.
A variable scope may have a parent scope.
When looking for a variable for value retrieval or assignation, Yadrol will search in the current scope, then its parent, etc.
When assigning to a variable that has not been found, Yadrol creates it in the current scope.

Some expressions spawn new variable scopes in order to evaluate sub-expressions.

## Data conversions

|     | boolean | integer | string | list | map | function |
|-----|---------|---------|--------|------|-----|----------|
|boolean| | `false` -> `0`<br>`true` -> `1` | `false` -> `""`<br>`true` -> `"true"` | singleton<sup>1</sup> | singleton^2 | generator^3 |

# Operator precedence

# Language constructs

## Literals

## Arithmetic operators

## Import

## Control structures

### Grouping

### Sequence

### Conditional

### For loops

### Repeat loops

## Conversion

## Container operators

## Boolean operators

## Comparison operators

## Assignment

## Dice

## Native

## Scopes