## Some Background
_**In my infinite knowledge of programming languages and after 50 minutes of Google searching, I decided to make this master piece. At some point I needed a standard library for Grund, but I'm an idiot. So through many revisions, we came across the very Slander full library. It got this name from the many computer science nerds I know who go, "Dear God, what the hell is that thing?" In any case, I thought it was amusing.**_
## Short note
**Every thing here goes by a label. For example GF_ stands for a Grund Function. I will keep a list here for easier navigation.**
1. GF: Grund Function
1. GL: Grund List Function
## GF_WRITE_LN
The GF_WRITE_INLINE function takes a variable number of arguments, which can be any combination of strings, numbers, Booleans, null values, or lists. It prints each argument to the console on the same line, separated by spaces, and then prints a newline character at the end.
```rust
GF_WRITE_LN("Hello, world!");
// Prints: Hello, world!

GF_WRITE_LN("The answer is", 42);
// Prints: The answer is 42

GF_WRITE_LN(true, [1, 2, 3]);
// Prints: true [1, 2, 3]
```
## GF_WRITE
The GF_WRITE function is similar to GF_WRITE_INLINE, but it does not print a newline character at the end.
```rust
GF_WRITE("Hello, world!");
// Prints: Hello, world!

GF_WRITE("The answer is", 42);
// Prints: The answer is 42

GF_WRITE(true, [1, 2, 3]);
// Prints: true [1, 2, 3]
```
## GF_INPUT
The GF_WRITE_INPUT function reads a line of text from the console and returns it as a string. If an "INT" or "FLOAT" argument is provided, the function will try to parse the input as a integer or floating-point number, respectively.
```rust 
GF_INPUT();
// Prompts the user for input and returns the input as a string.

GF_INPUT("INT");
// Prompts the user for input, tries to parse it as an integer, and returns the integer.

GF_INPUT("FLOAT");
// Prompts the user for input, tries to parse it as a floating-point number, and returns the number.
```
## GF_KEY
The GF_GET_KEY function checks if a key has been pressed on the console. If a key has been pressed, it returns the character that was pressed as a string. If no key has been pressed, it returns null.
```rust
GF_KEY();
// If a key has been pressed, returns the character that was pressed as a string.
// If no key has been pressed, returns null.
```
## GF_INDEX_CHAR
The GF_INDEX_CHAR function takes two arguments: a string and an integer. It returns the character at the specified index in the string.
```rust
GF_INDEX_CHAR("hello", 1);
// Returns "e".

GF_INDEX_CHAR("hello", 5);
// Returns "o".
```
If the specified index is out of range (i.e. less than 0 or greater than or equal to the length of the string), the function will

## GF_PARSER

The `GF_PARSER` function takes two arguments: a string and an object to be parsed. The string should be either "INT" to parse the object as an integer, or "FLOAT" to parse it as a floating-point number. The function returns the parsed value as a number.

**Syntax:**
```rust
GF_PARSER("INT", object)
GF_PARSER("FLOAT", object)
```
**Parameters:**

- `"INT"` or `"FLOAT"`: The type of value to parse the object as.
- `object`: The object to be parsed.

**Returns:**

- The parsed value as a number.

**Examples:**
```rust
GF_PARSER("INT", "123") // Returns 123
GF_PARSER("FLOAT", "3.14") // Returns 3.14
```
## GF_CLS
Finally a Function to clear the console only 4 versions Late!
Clears Screen.
```rust 
GF_CLS()
```

## GF_CURSOR_MOVE
This is a Grund program that uses the GF_CURSOR_MOVE and GF_WRITE functions.

1. The program starts by calling the **`GF_CURSOR_MOVE`** function with two integers, 10 and 10, as arguments. This function moves the console cursor to the position (10,10) on the console.

2. The **`GF_WRITE`** function is called with the argument "SUS" . This function will print the string "SUS" on the console at the position where the cursor was moved in step 1.

Here is an example of how to use the GF_CURSOR_MOVE and GF_WRITE functions in a Grund program:
```rust
GF_CURSOR_MOVE(10,10);
GF_WRITE("SUS");
```
## GF_RANDOM
This is a Grund program that uses the GF_RANDOM and GF_WRITE functions.

1. The program starts by calling the **`GF_RANDOM`** function with two integers, 1 and 10, as arguments. This function creates a random number between the range.

2. The **`GF_WRITE`** function is called with the argument "x" . This function will print the INT "x" on the console .

Here is an example of how to use the GF_RANDOM and GF_WRITE functions in a Grund program:
```rust
x = GF_RANDOM(1,10)
GF_WRITE_LN(x)
```
## GF_LENGTH
Here is an example of how to use the GF_LENGTH function in a Grund program:
```rust
x = [1,2,3,4,5]
length = GF_LENGTH(x)
GF_WRITE(length) // prints 5
```
This program creates a list "x" with values [1,2,3,4,5], calls the GF_LENGTH function passing the list as an argument and assigns the returned value to a variable named length, and then calls the GF_WRITE function passing the length variable as an argument, it will print 5 as the length of the list.

## GF_CONTAINS

The `GF_CONTAINS` function takes an `object` and an `element` as input and returns a Boolean value indicating whether the specified element is present in the input object.

### Parameters

- `obj` (required): An `object` to be searched for the presence of the specified `element`.
- `elem` (required): An `object` to be searched for in the `obj`.

### Return Value

The function returns a Boolean value `True` if the specified `element` is found in the input `obj`, and `False` otherwise.

### Example
```rust
x = "SUS"
IF GF_CONTAINS(x, "U"):
GF_WRITE_LN("WACK")
END
```
In the above example, `x` is a string with the value "SUS". The `GF_CONTAINS` function is called with `x` as its first argument and the string "U" as its second argument. Since `x` contains the substring "U", the `GF_CONTAINS` function returns `True`, and the `GF_WRITE_LN` function is called with the string "WACK" as its argument, which outputs "WACK" to the console. 
```rust
y = ["S", "U", "S"]
IF GF_CONTAINS(y, "U"):
GF_WRITE_LN("WACK")
END
```
In the above example, `y` is a list with the value `["S", "U", "S"]`. The `GF_CONTAINS` function is called with `y` as its first argument and the string "U" as its second argument. Since `y` contains the element "U", the `GF_CONTAINS` function returns `True`, and the `GF_WRITE_LN` function is called with the string "WACK" as its argument, which outputs "WACK" to the console.
## GL_REMOVE
Removes a value from a list!
The `GL_REMOVE` function takes two arguments: a **List** and an _object_, not index. 

**Syntax:**
```rust
GL_REMOVE(list, object)
```
**Parameters:**
- `"LIST"`: The type of value to parse the object as.
- `OBJECT`: The object to be removed.


**Examples:**
```rust
x = [1,2,3] // Create List
GL_REMOVE(x,1) // Removed 1 from list
GF_WRITE_LN("ITEM: ",x) //Print 
```

## GL_ADD
```rust
x = []  //initialize an empty list

GL_ADD(x, 1) //append the value 1 to the list x

GL_ADD(x, 2) //append the value 2 to the list x

GL_ADD(x, "hello") //append the string "hello" to the list x

GF_WRITE(x) //print the contents of the list x, which should be [1, 2, "hello"]
```
In this example, we first initialize an empty list "x". We then call the GL_ADD function twice to append the values 1 and 2 to the list. We also call the GL_ADD function to append the string "hello" to the list. Finally, we use the built-in print function to display the contents of the list, which should be [1, 2, "hello"].

It's worth noting that the function GL_ADD doesn't return any value, it modifies the passed list in place.

## GL_CONTAINS

The `GF_PARSER` function takes two arguments: a string and an object to be parsed. The string should be either "INT" to parse the object as an integer, or "FLOAT" to parse it as a floating-point number. The function returns the parsed value as a number.

**Syntax:**
```rust
GF_PARSER("INT", object)
GF_PARSER("FLOAT", object)
```
**Parameters:**

- `"INT"` or `"FLOAT"`: The type of value to parse the object as.
- `object`: The object to be parsed.

**Returns:**

- The parsed value as a number.

**Examples:**
```rust
GF_PARSER("INT", "123") // Returns 123
GF_PARSER("FLOAT", "3.14") // Returns 3.14
```