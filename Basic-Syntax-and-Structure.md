Basic Syntax and Structure
--------------------------

This section covers the fundamental building blocks of C++ programs, including program structure, comments, variables, operators, input/output, control flow, and functions. Understanding these concepts is crucial for writing any C++ program.

### C++ Program Structure

A typical C++ program consists of the following components:

-   **Headers:** These files (with the `.h` or `.hpp` extension) contain declarations of functions, classes, and variables that are used in your program. They are included using the `#include` directive.
-   **`main` function:** This is the entry point of your program. Execution begins here.
-   **Statements:** These are the individual instructions that make up your program. Each statement ends with a semicolon (;).
-   **Functions:** These are reusable blocks of code that perform specific tasks.

**Example:**

```cpp
#include <iostream> // Include the input/output stream library

int main() {
    std::cout << "Hello, world!" << std::endl; // Output "Hello, world!" to the console
    return 0; // Indicate successful program termination
}
```

### Comments

Comments are used to explain your code and make it more readable. They are ignored by the compiler.

-   **Single-line comments:** Start with `//`.
-   **Multi-line comments:** Enclosed between `/*` and `*/`.

**Example:**

```cpp
// This is a single-line comment

/*
This is a
multi-line comment
*/

```

### Variables and Data Types

Variables are used to store data in your program. Each variable has a name and a data type that specifies the kind of information it can hold.

-   **Common data types:**
    -   `int`: Integers (whole numbers)
    -   `float`, `double`: Floating-point numbers (decimals)
    -   `char`: Characters (single letters or symbols)
    -   `bool`: Boolean values (`true` or `false`)
    -   `string`: Sequences of characters (text)

**Example:**

```cpp
int age = 30;
double price = 19.99;
char grade = 'A';
bool isLoggedIn = true;
std::string name = "Alice";
```

### Operators

Operators perform operations on variables and values.

-   **Arithmetic operators:** `+`, `-`, `*`, `/`, `%` (modulo)
-   **Comparison operators:** `==`, `!=`, `<`, `>`, `<=`, `>=`
-   **Logical operators:** `&&` (and), `||` (or), `!` (not)
-   **Assignment operator:** `=`
-   **Other operators:** `++`, `--`, `+=`, `-=`, etc.

**Example:**

```cpp
int sum = 5 + 3; // sum is 8
bool isEqual = (sum == 8); // isEqual is true
```

### Input/Output

C++ provides ways to interact with the user and display information.

-   **`std::cout`:** Used for outputting data to the console.
-   **`std::cin`:** Used for getting input from the user.
-   **`std::endl`:** Inserts a newline character and flushes the output buffer.

**Example:**

```cpp
int number;
std::cout << "Enter a number: ";
std::cin >> number;
std::cout << "You entered: " << number << std::endl;
```

### Control Flow

Control flow statements determine the order in which your code is executed.

-   **`if`, `else if`, `else`:** Execute different code blocks based on conditions.
-   **`switch`:** Select one of several code blocks based on the value of an expression.
-   **`for` loop:** Repeat a block of code a specific number of times.
-   **`while` loop:** Repeat a block of code as long as a condition is true.
-   **`do-while` loop:** Similar to `while`, but the code block is executed at least once.

**Example:**

```cpp
if (age >= 18) {
    std::cout << "You are an adult." << std::endl;
} else {
    std::cout << "You are a minor." << std::endl;
}
```

### Functions

Functions are reusable blocks of code that perform specific tasks. They help organize your code and make it more manageable.
-   **Function declaration:** Specifies the function's name, return type, and parameters.
-   **Function definition:** Contains the actual code that the function executes.
-   **Function call:** Executes the function's code.

**Example:**

```cpp
int add(int a, int b) { // Function declaration and definition
    return a + b;
}

int result = add(2, 3); // Function call
std::cout << "The result is: " << result << std::endl;
```

By mastering these basic syntax and structure elements, you'll have a solid foundation for writing more complex and sophisticated C++ programs. Remember to practice and experiment with these concepts to strengthen your understanding!