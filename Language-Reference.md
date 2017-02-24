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

The insert order of keys is preserved.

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

## Data conversion

### Conversion to boolean

#### From undef

`undef` converts to `false`.

#### From integer

`0` converts to `false`, all other values convert to `true`

#### From string

The empty string converts to `false`, all other strings convert to `true`.

#### From list

The empty list converts to `false`, non-empty lists convert to `true`.

#### From map

The empty map converts to `false`, non-empty maps convert to `true`.

#### From function

If the function takes no argument, then its body is evaluated as a boolean.

Other functions convert to `false`.

### Conversion to integer

#### From undef

`undef` converts to `0`.

#### From boolean

`false` converts to `0`.

`true` converts to `1`.

#### From string

Strings are converted to integer by parsing its contents assuming the number is written in base 10.

If the contents cannot be parsed as an integer, the the string converts to `0`.

#### From list

A list converts into the sum of each of its elements.
If an element is not an integer, then it is converted to an integer.

The empty list converts to `0`

#### From map

A map converts into the sum of each of its values.
If a value is not an integer, then it is converted to an integer.
Map keys do not enter into account in the conversion.

The empty map converts to `0`

#### From function

If the function takes no argument, then its body is evaluated as an integer.

Other functions convert to an undefined integer.
Two identical functions always convert to the same integer.

### Conversion to string

#### From undef

`undef` converts to the empty string.

#### From boolean

`false` converts to the empty string.

`true` converts to `"true"`.

#### From integer

An integer converts to a string that represents the number in base 10.

#### From list

A list converts to the concatenation of each of its elements.
If an element is not a string, then it is converted to a string.

The empty list converts to the empty string.

#### From map

A map converts to the concatenation of each of its values.
If a value is not a string, then it is converted to a string.
Map keys do not enter into account in the conversion.

The empty map converts to the empty string.

#### From function

If the function takes no argument, then its body is evaluated as a string.

Other functions convert to an undefined string.
Two identical functions always convert to the same string.

### Conversion to list

#### From undef

`undef` converts into an empy list.

#### From boolean, integer, or string

A Scalar converts into a list with a single element.

#### From map

A map converts into a list that contains all the values.
The key insert order is preserved in the list.

#### From function

If the function takes no argument, then its body is evaluated as a list.

Other functions convert to singleton list as for scalars.

### Conversion to map

#### From undef

`undef` converts into an empy map.

#### From boolean, integer, or string

A Scalar converts into a map with a single value, the key is `"_"`.

#### From list

A list converts into a map that contains all the elements.
The keys are string representations of the element index.

#### From function

If the function takes no argument, then its body is evaluated as a map.

Other functions convert to singleton map as for scalars.

### Conversion to function

Non-function values convert into a function that takes no argument.
The body of this function evaluates to a value equal to the original.

# Operator precedence

| **Operators** | **Associative** |
|:-------------:|:-----------------:|
| `;` | yes |
| `=` | no |
| `if`/`then`/`else` `for`/`in`/`if` `repeat`/`if`/`while` | no |
| `or` | yes |
| `and` | yes |
| `not` | no |
| `===` `!==` `==` `!=` `>` `<` `>=` `<=` | no |
| `in` | no |
| `<<` | no |
| `..` | no |
| `+` `-` | yes |
| `*` `/` `%` | yes |
| `+`<sup>1</sup> `-`<sup>1</sup> | no |
| `highest` `lowest` `first` `mast` `of` | no |
| `draw` | no |
| `d` | no |
| `count` `sorted` `reversed` `shuffled` `string` `boolean` `integer` `list` `map` `count` `count` `count` `count` `count` | no |
| `.` `[]`<sup>2</sup> `()`<sup>3</sup> | yes |

<sup>1</sup> Unary sign operator
<sup>2</sup> Subscript brackets
<sup>3</sup> Function call


# Language constructs

## Literals

### Undef

    **undef**

### Boolean

    **false**
    **true**

### Integer

    **[0-9]+**

### String

    **"**...**"**

#### Character escape

Characters may be escaped with a backslash (`\\`).

| **Escape** | **Effect** |
|:----------:|:----------:|
| `\\n` | newline |
| `\\r` | carriage return |
| `\\t` | horizontal tab |
| `\\*x*` | *x* |

#### Expression interpolation

A sequence of character enclosed by a pair of dollar signs (`$`) is parsed as an expression and replaced by evaluating this expression as a string. 

## Identifiers

    [A-Z_a-z][0-9A-Z_a-z]*
    **'** ... **'**

Identifiers start with a letter or an undescore character and may be followed by zero or several letters, digits, or underscore.
Identifiers that contain any other characters must be enclosed between single quotes.

An identifier is an expression that evaluates to the value assigned to a variable in the current scope or its parent.

## Arithmetic operators

    *expr* **+** *expr*
    *expr* **-** *expr*
    *expr* ***** *expr*
    *expr* **/** *expr*
    *expr* **%** *expr*

The left and right expressions are evaluated as integers, then the arthmetic operator is applied.

| **Operator** | **Operation** |
|:------------:|:-------------:|
| `+` | addition |
| `-` | substraction |
| `*` | multiplication |
| `/` | integer division |
| `%` | division remainder |

## Import

    **import** [*obj* **=**] *address* [**:** *name* *name* ...]

Look for a stream of Yadrol expressions, and evaluates it.

*address* is an identifier that represents the location where Yadrol will look for the stream.

The expression in the stream is evaluated in a fresh scope, then this scope is merged in the current scope.
Therefore the imported variables will not be visible outside the current scope.

*name* are identifiers that specify the names in the import scope that will be merged.
If no name is specified, then all variables are visible in the current scope.

*obj* is an identifier, if it is specified then the scope in which the stream is evaluated is not merged into the current scope.
Instead the scope is stored as an object in the variable named *obj* in the current scope.
The imported names are accessible through subscript constructs.

### Addresses

The command-line tool accept the following addresses:

- standard library name, see XXX
- path to a Yadrol file, relative paths will be searched in the input paths
- URL that points to a Yadrol file

## Control structures

### Grouping

    **(** *expr* **)**

Parentheses are used to override operator precedence.

### Sequence

    *expr* **;** *expr* [**;** *expr* ...]

In the sequence, the expressions are evaluated in order.
The value of the sequence is the value of the last expression in the sequence, the values of the preceding expressions are discarded.

### Conditional

    **if** *condition* **then** *texpr* **else** *fexpr*

*condition* is evaluated as a boolean.
If the result is `true`, then *texpr* is evaluated, otherwise *fexpr* is evaluated.

### For loops

    [*out*] **for** [[*index* **,**] *item* **in**] *container* [**if** *condition*]

Evaluates *container* as a list or a map, then iterates through the elements to produce a list or a map.

If *out* is specified, then it is evaluated for each element of *container* and the values are stored in the result.
If *out* is omitted, then the result contains the elements of *container*.

If *condition* is specified, then it is evaluated as a boolean for each element of *container*.
An element is added to the result only if the value is `true`.

*container* is evaluated in the current scope.
*out* and *condition* are evaluated in a fresh scope, with the current scope as parent.
The current *container* item is stored in the variable specified by the *item* identifier.
If *item* is omitted, then the current element is stored in a variable named `_`.

If the *index* identifier is specified, then the index of the current element is stored in this variable.
When *container* is a map, then *index* contains the name of the current element.
If *index* is omitted, then the index of the current element is not available.

If *condition* is a comparison between *item* and something, then the left part of the comparison can be omitted.

Both *out* and *condition* are optional, but either one must be present.

### Repeat loops

    **repeat** *expr* **if** *condition*
    **repeat** *expr* **while** *condition*
    **while** *condition* **repeat** *expr*

In the first form, evaluate *expr*, then evaluates *condition* as a boolean.
If the result of *condition* is `true`, then evaluate *expr* again.
The result is an array containing the first, and possibly the second, result of the evaluation of *expr*.

In the second form, *expr* and *condition* are evaluated again until *condition* evaluates to `false`.
The result is a list with at least one element containing the successive values of *expr*.

The third form resembles the second but *condition* is evaluated before *expr*.
The result is a list, possibly empty, containing the successive values of *expr*.

*expr* and *condition* are evaluated in a fresh scope with the current scope as parent.
In the first and second forms the result of the last evaluation of *expr* is accessible to *cond* through the variable named `_`.

If *condition* is a comparison between *item* and something, then the left part of the comparison can be omitted.

## Conversion

    **string** *expr*
    **boolean** *expr*
    **integer** *expr*
    **list** *expr*
    **map** *expr*

Evaluate *expr* forcing the evaluation type.

## List constructor

    **[]**
    **[** *item* **,** *item* **,** ... **]**

Evaluate each *item* expression and return a list containing the results.

## Map constructor

    **{}**
    **{** *name* **:** *item* **,** *name* **:** *item* ... **}**

Evaluate each *item* expression and return a map containing the results, the name of each item is specified by the *name* identifiers.

## Subscript

    *container* **[** *index** **]**
    *map* **.** *name*





## Boolean operators

## Comparison operators

## Assignment

    *lvalue* **=** *rvalue*

Evaluate *rvalue* and assigns the result to the *lvalue* expression.

### Variable

If *lvalue* is an identifier, then the value is stored in the specified variable in the current scope.

### Subscript

If *lvalue* is a subscript, then the lef

## Dice

## Native

## Scopes