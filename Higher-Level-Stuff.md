# While Loops
A while loop is a control structure that allows a program to repeatedly execute a block of code as long as a given condition is true. This is useful for performing operations on collections of data, such as iterating over a list or dictionary, or for implementing algorithms that require repeated execution of a certain set of instructions.

In Grund, while loops are defined using the WHILE keyword, followed by a condition and a block of code to be executed. The block of code will be executed repeatedly until the condition evaluates to false. Here is an example of a while loop in Grund:
```rust
// This example shows how to use a while loop to print the numbers from 1 to 10.

i = 1  // Initialize the loop counter.

WHILE i <= 10:  // The loop will continue as long as i is less than or equal to 10.
  GF_WRITE(i)  // Print the current value of i.
  i++  // Increment the loop counter.
END
// When the loop finishes, i will be 11 and the condition will evaluate to false,
// so the loop will terminate.
```

In this example, the while loop will execute the code inside the block ten times, printing the numbers from 1 to 10. The loop counter i is initialized to 1, and the condition i <= 10 is checked at the beginning of each iteration. If the condition is true, the code inside the block will be executed, and then i will be incremented by 1. This process will continue until i reaches 11, at which point the condition will evaluate to false and the loop will terminate.

# Functions
A function is a self-contained block of code that performs a specific task. Functions are a fundamental building block of any programming language, as they allow developers to write modular and reusable code. Functions can be defined once and then called multiple times from different parts of a program, making it easy to organize and maintain complex codebases.

In Grund, functions are defined using the FUNK keyword, followed by a function name and a list of parameters (if any). The body of the function is defined in a block of code that follows the parameters. Here is an example of a function definition in Grund:
```rust
// This example shows how to define and call a simple function in Grund.

FUNK add(x, y):  // Define a function named "add" that takes two parameters, x and y.
  result = x + y  // Perform the addition and store the result in a local variable.
  GF_WRITE(result)  // Print the result.
END
add(1, 2)  // Call the "add" function with the arguments 1 and 2.
//This will print the result of 1 + 2, which is 3.
```
In this example, the add function is defined to take two parameters, x and y, and to perform the addition of these two values. The result of the addition is then stored in a local variable named result and printed using the GF_WRITE function. The add function is then called, with the arguments 1 and 2, which will print the result of 1 + 2, which is 3.

# Collections
Grund supports two types of collections: lists and dictionaries. A list is an ordered collection of values, where each value can be accessed by its position in the list. A dictionary is a collection of key-value pairs, where each value can be accessed by its corresponding key.

## Lists
A list in Grund is declared using the list non-terminal, which is defined as a sequence of expressions enclosed in square brackets. Here is an example of a list declaration and access in Grund:
```rust
// This example shows how to declare and access a list in Grund.

numbers = [1, 2, 3, 4, 5]  // Declare a list named "numbers" and assign some values to it.
GF_WRITE(numbers[0])  // Print the first element of the list.
GF_WRITE(numbers[2])  // Print the third element of the list.
GF_WRITE(numbers[4])  // Print the fifth element of the list.
```
In this example, the numbers list is declared and initialized with five values. The first, third, and fifth elements of the list are then accessed and printed using the GF_WRITE function. In Grund, list indexes start at 0, so the first element of the list is accessed using the index 0, the second element is accessed using the index 1, and so on.

# IF Statements
In Grund, if statements are used to conditionally execute a block of code based on the truth value of an expression. An if statement consists of the IF keyword, followed by an expression, followed by a block of code. If the expression evaluates to true, the code in the block will be executed. Here is an example of an if statement in Grund:
```rust
// This example shows how to use an if statement in Grund.

x = 1
y = 2

IF x > y:  // If the value of x is greater than the value of y,
  GF_WRITE("x is greater than y")  // print a message.
END  // End the if statement.
```
In this example, the if statement compares the values of the x and y variables, and if the value of x is greater than the value of y, it prints the message "x is greater than y".

## ELSE and ELSE IF Clauses
Grund also supports else and else if clauses, which can be used in conjunction with if statements to provide alternative code paths depending on the truth value of different expressions. An else clause is used to specify a block of code that should be executed if the expression in the corresponding if statement evaluates to false. An else if clause is used to specify additional expressions and code blocks that should be tested if the previous expressions have evaluated to false. Here is an example of an if statement with else and else if clauses in Grund:
```rust 
// This example shows how to use else and elif clauses in Grund.

x = 1
y = 2
z = 3

IF x > y:  // If the value of x is greater than the value of y,
  GF_WRITE("x is greater than y")  // print a message.
ELSE IF x > z:  // Otherwise, if the value of x is greater than the value of z,
  GF_WRITE("x is greater than z")  // print a different message.
ELSE:  // Otherwise, if none of the previous conditions are true,
  GF_WRITE("x is not greater than y or z")  // print a third message.
END  // End the if statement.
```
In this example, the if statement compares the values of the x, y, and z variables, and depending on the values of these variables, different messages are printed. If the value of x is greater than the value of y, the message "x is greater than y" is printed. If the value of x is not greater than the value of y, but is greater than the value of z, the message "x is greater than z" is printed. Otherwise, if the value of

# Here is an example Grund program that uses many of the features we have discussed so far
```rust
// This example program uses a variety of Grund language features,
// including if statements, while loops, for loops, and functions.

// Define a function named "fizzbuzz" that takes a single parameter, "n".
FUNK fizzbuzz(n):
  // If the value of n is divisible by both 3 and 5,
  IF n % 3 == 0 AND n % 5 == 0:
    GF_WRITE_LN("FizzBuzz")  // print "FizzBuzz".
  // Otherwise, if the value of n is divisible by 3,
  END
  ELSE IF n % 3 == 0:
    GF_WRITE_LN("Fizz")  // print "Fizz".
  // Otherwise, if the value of n is divisible by 5,
  END
  ELSE IF n % 5 == 0:
    GF_WRITE_LN("Buzz")  // print "Buzz".
  // Otherwise, if none of the previous conditions are true,
  END
  ELSE:
    GF_WRITE_LN(n)  // print the value of n.
  // End the if statement.
  END
END  // End the function definition.

// Call the "fizzbuzz" function for the numbers 1 through 100.
i = 1
WHILE i <= 100:  // While the value of i is less than or equal to 100,
  fizzbuzz(i);  // call the "fizzbuzz" function with the argument i.
  i++  // Increment the value of i.
  END
```
This program defines a function named fizzbuzz that takes a single parameter, n, and uses an if statement to determine whether the value of n is divisible by 3, 5, or both, and prints the result.

# Structs
**A struct is a composite data type that allows you to group together multiple values of different types under a single name. Structs in this language are defined using the ```STRUK``` keyword, followed by the name of the struct and a block of code.**

Here is an example of a struct definition:
```rust
STRUK Item:
  STATIC
  {
    p = 10
  }
  THIS: snacks = 3;
  METH Item():
    
  END
END
```
This defines a struct called Item with a static field called p, initialized to 10, and an instance field called snacks, initialized to 3. It also defines an instance method called Item without any parameters or body.

The static keyword means that the field or method it is applied to is shared among all instances of the struct, rather than being unique to each instance. This means that if you change the value of a static field on one instance, it will also be changed on all other instances.

The ```THIS:``` keyword is used to define instance fields and methods, which are unique to each instance of the struct.


The ```METH``` keyword is used to define a method within a struct. The method definition includes the method's name, its parameters (if any), and its body.

Creating and Accessing Struct Instances
To create a new instance of a struct, use the => operator followed by the name of the struct and a block of code. For example:

```rust
x => Item<>
```
This creates a new instance of the Item struct and assigns it to the variable x.

To access a field or method of a struct instance, use the dot notation, with the instance name followed by a . and the field or method name. For example:

```rust
x.p = 3
GF_WRITE_LN(x.p)
```
This sets the value of the **p** field on the **x** instance to 3, and then prints the value using the ```GF_WRITE_LN``` function.

Using Struct Methods
To call a method on a struct instance, use the dot notation and the method name, followed by a pair of parentheses and any required arguments. For example:
```rust
x.Item()
```
This calls the Item method on the x instance with no arguments.

I hope this helps to give you an understanding of how to use structs in this language. Let me know if you have any further questions.
