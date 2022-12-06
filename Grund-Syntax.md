## Overview

Grund is a high-level, dynamically typed programming language. It supports a wide range of data types, including integers, floats, strings, booleans, and null values. Grund also has support for collections such as lists and dictionaries, as well as advanced features like functions and structures.

One of the key features of Grund is its flexibility and ease of use. Unlike statically typed languages, Grund does not require developers to explicitly declare the types of variables or function arguments. This allows for rapid development and easy experimentation, while still providing the power and expressiveness of a modern programming language.

Overall, Grund is a versatile and user-friendly language that is well-suited for a wide range of applications. Whether you are a beginner looking to learn to code, or an experienced developer looking for a flexible and expressive language, Grund is an excellent choice.

## Basic Syntax

Grund uses indentation to denote code blocks, with each level of indentation representing a nested code block. The language uses a colon (`:`) to indicate the start of a code block, and the keyword `END` to indicate the end of a code block.

Grund also uses a number of keywords to represent language constructs, such as `IF` for `if` statements, `ELSE IF` for `else if` statements, and `FUNK` for function definitions.

Here is a simple example of Grund code that demonstrates some of the language's basic syntax:
```rust
FUNK main():
  GF_WRITE("Hello, World!")
END
```
This program defines a `main` function that uses the `GF_WRITE` function to print the string "Hello, World!" to the output. It demonstrates the use of indentation, code blocks, and the `FUNK` keyword to define a function.

## Data Types

Grund supports a range of data types, including integers, floats, strings, booleans, and null.

### Integers

Integers are whole numbers, such as `1`, `2`, `3`, etc. Grund uses the `INTEGER` keyword to declare variables of integer type. Here is an example of an integer assignment in Grund:
```rust
x = 1
```
### Floats
Floats are numbers with decimal points, such as 1.0, 2.5, 3.1415, etc. Grund uses the FLOAT keyword to declare variables of float type. Here is an example of a float assignment in Grund:

```rust
x = 1.23
```
In this example, the variable x is declared as a float and assigned the value 1.23.

### Strings
Strings are sequences of characters, such as "Hello", "World", "foo", etc. Grund uses the STRING keyword to declare variables of string type. Here is an example of a string assignment in Grund:

```rust
x = "Hello, World!"
```
In this example, the variable x is declared as a string and assigned the value "Hello, World!".

### Booleans
Booleans are values that represent true or false. Grund uses the BOOL keyword to declare variables of boolean type. Here is an example of a boolean assignment in Grund:

```rust
x = true
```
In this example, the variable x is declared as a boolean and assigned the value true.

### Null
The NULL type in Grund represents a null or undefined value. Grund uses the NULL keyword to declare variables of null type. Here is an example of a null assignment in Grund:

x = NULL
In this example, the variable x is declared as a null type and assigned the value NULL.

