
## Basic Syntax

 The language uses a colon (`:`) to indicate the start of a code block, and the keyword `END` to indicate the end of a code block. The language can also use the traditional brackets `{` `}`.

Grund also uses a number of keywords to represent language constructs, such as `IF` for `if` statements, `ELSE IF` for `else if` statements, and `FUNK` for function definitions.

Here is a simple example of Grund code that demonstrates some of the language's basic syntax:
```rust
FUNK main():
  GF_WRITE("Hello, World!")
END
```
This program defines a `main` function that uses the `GF_WRITE` function to print the string "Hello, World!" to the output. It demonstrates the use of indentation, code blocks, and the `FUNK` keyword to define a function.
## Variables 
All variables are passed by value. A normal assignment looks like ```var ID = TYPE ```, and for global variables, the ID must start with an ``` _ ```. Some examples of this are ```var  _x = 3 ``` . The underscore describes it as global. Global and local variables can share the same name without issue, as they are internally stored separately.
### The Var Keyword
Note: all variable declerations must be prefixed with the `VAR` or `var` keyword after the grund 2.0 update. 
This was nessesary for possible type decleration down the line.

## Data Types

Grund supports a range of data types, including integers, floats, strings, booleans, and null.

### Integers

Integers are whole numbers, such as `1`, `2`, `3`, etc. Grund uses the `INTEGER` keyword to declare variables of integer type. Here is an example of an integer assignment in Grund:
```rust
var x = 1
```
### Floats
Floats are numbers with decimal points, such as 1.0, 2.5, 3.1415, etc. Grund uses the FLOAT keyword to declare variables of float type. Here is an example of a float assignment in Grund:

```rust
var x = 1.23
```
In this example, the variable x is declared as a float and assigned the value 1.23.

### Strings
Strings are sequences of characters, such as "Hello", "World", "foo", etc. Grund uses the STRING keyword to declare variables of string type. Here is an example of a string assignment in Grund:

```rust
var x = "Hello, World!"
```
In this example, the variable x is declared as a string and assigned the value "Hello, World!".

### Booleans
Booleans are values that represent true or false. Grund uses the BOOL keyword to declare variables of boolean type. Here is an example of a boolean assignment in Grund:

```rust
var x = true
```
In this example, the variable x is declared as a boolean and assigned the value true.

### Null
The NULL type in Grund represents a null or undefined value. Grund uses the NULL keyword to declare variables of null type. Here is an example of a null assignment in Grund:

```rust
var x = NULL
```
In this example, the variable x is declared as a null type and assigned the value NULL.

# Return Statement

In Grund, the `var _return = value` statement is used within functions to specify a return value without immediately terminating the function's execution. This statement allows the function to continue executing any remaining code after setting the return value.

## Syntax:
```rust 
var _return = value
```
- var: The keyword used to declare variables in Grund.

- _return: The variable name required to store the return value.

- value: The expression or value that will be returned by the function.

## Usage:

The ```var _return = value``` statement is typically placed within the body of a function to specify the value that the function will return once its execution is complete. Unlike some other programming languages where a return statement immediately exits the function, in Grund, this statement sets the return value but allows the function to continue executing any remaining code before ultimately returning the specified value.

## Example:
```rust
FUNK calculate_sum(a, b):
    var sum = a + b
    var _return = sum  // Set the return value to the sum
    // Any code placed here will still execute
END 
```
## Notes:

   -  The var _return = value statement is optional. If it's omitted, the function will implicitly return the functions signiture.
    
- This approach allows for more flexibility in function execution, as it enables additional operations or cleanup tasks to be performed before returning a value.
 - It's important to ensure that the var _return = value statement is placed where it accurately represents the intended return value of the function.