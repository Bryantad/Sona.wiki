# Appendix A: Sona Language Quick Reference

_"Keep this reference handy while you code - even experienced programmers look things up constantly!"_

## Table of Contents

-   [Basic Syntax](#basic-syntax)
-   [Data Types](#data-types)
-   [Variables and Assignment](#variables-and-assignment)
-   [Operators](#operators)
-   [Control Flow](#control-flow)
-   [Functions](#functions)
-   [Built-in Functions](#built-in-functions)
-   [String Methods](#string-methods)
-   [Array/List Operations](#arraylist-operations)
-   [Dictionary Operations](#dictionary-operations)
-   [Common Patterns](#common-patterns)
-   [Error Handling](#error-handling)

## Basic Syntax

### Comments

```sona
// Single-line comment
/* Multi-line comment
   can span multiple lines */

// TODO: Implement this feature
// FIXME: This has a bug
// NOTE: Important information
```

### Statement Termination

```sona
// Statements end with newlines (no semicolons needed)
let name = "Alice"
let age = 25

// You can put multiple statements on one line with semicolons
let x = 10; let y = 20
```

### Code Blocks

```sona
// Use curly braces for code blocks
if condition {
    // code block
}

func my_function() {
    // function body
}
```

## Data Types

### Numbers

```sona
// Integers
let whole_number = 42
let negative = -17
let zero = 0

// Decimal numbers (floats)
let decimal = 3.14159
let scientific = 1.23e-4  // 0.000123
let negative_decimal = -2.5

// Number operations
let sum = 10 + 5        // 15
let difference = 10 - 3  // 7
let product = 4 * 6     // 24
let quotient = 15 / 3   // 5.0
let remainder = 17 % 5  // 2
let power = 2 ^ 3       // 8
```

### Strings

```sona
// String literals
let single_quotes = 'Hello'
let double_quotes = "World"
let empty_string = ""

// String interpolation
let name = "Alice"
let age = 25
let message = "Hello, ${name}! You are ${age} years old."

// Multi-line strings
let long_text = "This is a very long string
that spans multiple lines
and preserves line breaks"

// Escape sequences
let escaped = "Line 1\nLine 2\tTabbed\\"Quote\\""
```

### Booleans

```sona
let is_true = true
let is_false = false

// Boolean operations
let and_result = true && false   // false
let or_result = true || false    // true
let not_result = !true          // false
```

### Null/None

```sona
let empty_value = null
let uninitialized = null

// Checking for null
if value == null {
    print("Value is null")
}
```

## Variables and Assignment

### Variable Declaration

```sona
// Basic variable declaration
let variable_name = value

// Examples
let name = "Alice"
let age = 25
let is_student = true
let balance = 1000.50
```

### Variable Naming Rules

```sona
// Valid names
let user_name = "alice"
let firstName = "Bob"        // camelCase (less common in Sona)
let count2 = 5
let _private = "hidden"
let MAX_SIZE = 100          // constants (convention)

// Invalid names (would cause errors)
// let 2count = 5           // starts with number
// let user-name = "test"   // contains hyphen
// let for = "keyword"      // reserved keyword
```

### Assignment Patterns

```sona
// Simple assignment
let x = 10

// Multiple assignment
let a = 1
let b = 2
let c = 3

// Reassignment
let counter = 0
counter = counter + 1

// Compound assignment (if supported)
counter += 1    // same as: counter = counter + 1
counter *= 2    // same as: counter = counter * 2
```

## Operators

### Arithmetic Operators

```sona
let a = 10
let b = 3

let addition = a + b        // 13
let subtraction = a - b     // 7
let multiplication = a * b  // 30
let division = a / b        // 3.333...
let remainder = a % b       // 1
let exponentiation = a ^ b  // 1000

// Order of operations (PEMDAS)
let result = 2 + 3 * 4      // 14 (not 20)
let with_parens = (2 + 3) * 4  // 20
```

### Comparison Operators

```sona
let x = 10
let y = 5

let equal = x == y          // false
let not_equal = x != y      // true
let greater = x > y         // true
let greater_equal = x >= y  // true
let less = x < y           // false
let less_equal = x <= y    // false

// String comparison
let name1 = "Alice"
let name2 = "Bob"
let alphabetical = name1 < name2  // true (A comes before B)
```

### Logical Operators

```sona
let a = true
let b = false

let and_op = a && b         // false (both must be true)
let or_op = a || b          // true (at least one must be true)
let not_op = !a             // false (flips the value)

// Short-circuit evaluation
let result = false && expensive_function()  // expensive_function() not called
let result2 = true || expensive_function()  // expensive_function() not called
```

### String Operators

```sona
let first = "Hello"
let second = "World"
let greeting = first + " " + second  // "Hello World"

// String comparison
let is_same = "hello" == "hello"     // true
let is_different = "Hello" != "hello"  // true (case sensitive)
```

## Control Flow

### Conditional Statements

```sona
// Basic if statement
if condition {
    // code to execute if condition is true
}

// If-else
if condition {
    // code if true
} else {
    // code if false
}

// If-else if-else
if score >= 90 {
    print("A grade")
} else if score >= 80 {
    print("B grade")
} else if score >= 70 {
    print("C grade")
} else {
    print("Below C")
}

// Nested conditions
if age >= 18 {
    if has_license {
        print("Can drive")
    } else {
        print("Need license")
    }
} else {
    print("Too young to drive")
}
```

### Loops

#### For Loops

```sona
// Range-based for loop
for i in range(1, 6) {      // 1, 2, 3, 4, 5
    print(i)
}

for i in range(0, 10, 2) {  // 0, 2, 4, 6, 8 (step by 2)
    print(i)
}

for i in range(10, 0, -1) { // 10, 9, 8, 7, 6, 5, 4, 3, 2, 1
    print(i)
}

// Array iteration
let numbers = [1, 2, 3, 4, 5]
for num in numbers {
    print(num)
}

// String iteration
let word = "hello"
for char in word {
    print(char)  // h, e, l, l, o
}
```

#### While Loops

```sona
// Basic while loop
let count = 0
while count < 5 {
    print(count)
    count = count + 1
}

// Input validation loop
let valid_input = false
while !valid_input {
    print("Enter a number between 1 and 10:")
    let input = parse_number(input())
    if input >= 1 && input <= 10 {
        valid_input = true
        print("Thank you!")
    } else {
        print("Invalid input, try again.")
    }
}
```

#### Loop Control

```sona
// Break - exit loop early
for i in range(1, 11) {
    if i == 5 {
        break  // Exit when i equals 5
    }
    print(i)  // Prints 1, 2, 3, 4
}

// Continue - skip to next iteration
for i in range(1, 11) {
    if i % 2 == 0 {
        continue  // Skip even numbers
    }
    print(i)  // Prints 1, 3, 5, 7, 9
}
```

## Functions

### Function Definition

```sona
// Basic function
func function_name() {
    // function body
}

// Function with parameters
func greet(name) {
    print("Hello, " + name + "!")
}

// Function with return value
func add(a, b) {
    return a + b
}

// Function with default parameters
func greet_with_style(name, greeting = "Hello") {
    return greeting + ", " + name + "!"
}
```

### Function Calls

```sona
// Calling functions
greet("Alice")                    // "Hello, Alice!"
let sum = add(5, 3)              // 8
let message = greet_with_style("Bob")  // "Hello, Bob!"
let custom = greet_with_style("Charlie", "Hi")  // "Hi, Charlie!"
```

### Advanced Function Features

```sona
// Variable number of arguments
func sum_all(numbers...) {
    let total = 0
    for num in numbers {
        total = total + num
    }
    return total
}

let result = sum_all(1, 2, 3, 4, 5)  // 15

// Function returning multiple values
func divide_with_remainder(dividend, divisor) {
    let quotient = dividend / divisor
    let remainder = dividend % divisor
    return {"quotient": quotient, "remainder": remainder}
}

let result = divide_with_remainder(17, 5)
print("Quotient: " + result.quotient)    // 3.4
print("Remainder: " + result.remainder)  // 2
```

## Built-in Functions

### Input/Output

```sona
print("Hello, World!")           // Output text
print("Value:", 42)              // Output multiple values
let user_input = input()         // Get user input as string
let user_input = input("Enter name: ")  // Input with prompt
```

### Type Conversion

```sona
// To string
let text = to_string(42)         // "42"
let text = to_string(3.14)       // "3.14"

// To number
let num = parse_number("42")     // 42
let num = parse_number("3.14")   // 3.14
let num = parse_number("abc")    // null (invalid)

// To boolean
let bool = to_boolean("true")    // true
let bool = to_boolean("false")   // false
let bool = to_boolean(1)         // true
let bool = to_boolean(0)         // false
```

### Type Checking

```sona
let value = 42
print(type_of(value))            // "number"
print(type_of("hello"))          // "string"
print(type_of(true))             // "boolean"
print(type_of([1, 2, 3]))        // "array"
print(type_of({"key": "value"})) // "dictionary"
```

### Math Functions

```sona
// Basic math
let absolute = abs(-5)           // 5
let maximum = max(3, 7, 2)       // 7
let minimum = min(3, 7, 2)       // 2
let rounded = round(3.7)         // 4
let floored = floor(3.7)         // 3
let ceiling = ceil(3.2)          // 4

// Advanced math (if available)
let square_root = sqrt(16)       // 4
let power = pow(2, 3)           // 8
let sine = sin(0)               // 0
```

### Random Numbers

```sona
// Random integer between min and max (inclusive)
let random_int = random_between(1, 10)

// Random decimal between 0 and 1
let random_decimal = random()

// Random choice from array
let colors = ["red", "blue", "green"]
let chosen_color = random_choice(colors)
```

## String Methods

### Basic String Operations

```sona
let text = "Hello, World!"

// Length
let length = text.length         // 13

// Case conversion
let upper = text.upper()         // "HELLO, WORLD!"
let lower = text.lower()         // "hello, world!"

// Trimming whitespace
let spaced = "  hello  "
let trimmed = spaced.trim()      // "hello"

// Checking content
let contains = text.contains("World")     // true
let starts = text.starts_with("Hello")   // true
let ends = text.ends_with("!")          // true
```

### String Manipulation

```sona
let text = "Hello, World!"

// Substring
let part = text.substring(0, 5)  // "Hello"
let part2 = text.substring(7)    // "World!"

// Split and join
let words = text.split(", ")     // ["Hello", "World!"]
let rejoined = words.join(" - ") // "Hello - World!"

// Replace
let replaced = text.replace("World", "Sona")  // "Hello, Sona!"
let all_replaced = text.replace_all("l", "x") // "Hexxo, Worxd!"

// Repeat
let repeated = "Ha".repeat(3)    // "HaHaHa"
```

### String Formatting

```sona
// Padding
let padded = "5".pad_left(3, "0")    // "005"
let padded2 = "Hi".pad_right(5, " ") // "Hi   "

// Character access
let first_char = text[0]         // "H"
let last_char = text[text.length - 1]  // "!"

// Find position
let position = text.find("World")     // 7
let not_found = text.find("Python")  // -1
```

## Array/List Operations

### Array Creation and Access

```sona
// Creating arrays
let empty_array = []
let numbers = [1, 2, 3, 4, 5]
let mixed = ["hello", 42, true, null]
let nested = [[1, 2], [3, 4], [5, 6]]

// Accessing elements
let first = numbers[0]           // 1
let last = numbers[numbers.length - 1]  // 5
let second_row = nested[1]       // [3, 4]
let element = nested[1][0]       // 3
```

### Array Modification

```sona
let fruits = ["apple", "banana"]

// Adding elements
fruits = fruits + ["orange"]     // ["apple", "banana", "orange"]
fruits.push("grape")            // Add to end
fruits.unshift("mango")         // Add to beginning

// Removing elements
let last_fruit = fruits.pop()   // Remove and return last
let first_fruit = fruits.shift() // Remove and return first

// Inserting at position
fruits.insert(1, "kiwi")        // Insert at index 1

// Removing at position
let removed = fruits.remove_at(2) // Remove at index 2
```

### Array Operations

```sona
let numbers = [1, 2, 3, 4, 5]

// Length
let count = numbers.length       // 5

// Searching
let position = numbers.find(3)   // 2 (index of element 3)
let exists = numbers.contains(4) // true

// Slicing
let slice = numbers.slice(1, 4)  // [2, 3, 4]
let from_index = numbers.slice(2) // [3, 4, 5]

// Copying
let copy = numbers.copy()        // [1, 2, 3, 4, 5]

// Reversing
let reversed = numbers.reverse() // [5, 4, 3, 2, 1]
```

### Array Iteration

```sona
let numbers = [1, 2, 3, 4, 5]

// Basic iteration
for num in numbers {
    print(num)
}

// With index
for i in range(numbers.length) {
    print("Index ${i}: ${numbers[i]}")
}

// Filtering (if supported)
let evens = numbers.filter(func(n) { return n % 2 == 0 })

// Mapping (if supported)
let doubled = numbers.map(func(n) { return n * 2 })

// Reducing (if supported)
let sum = numbers.reduce(func(acc, n) { return acc + n }, 0)
```

## Dictionary Operations

### Dictionary Creation and Access

```sona
// Creating dictionaries
let empty_dict = {}
let person = {
    "name": "Alice",
    "age": 30,
    "city": "Portland"
}

// Nested dictionaries
let company = {
    "name": "Tech Corp",
    "employees": {
        "john": {"role": "developer", "salary": 75000},
        "jane": {"role": "designer", "salary": 70000}
    }
}

// Accessing values
let name = person.name           // "Alice"
let name2 = person["name"]       // "Alice" (alternative syntax)
let john_role = company.employees.john.role  // "developer"
```

### Dictionary Modification

```sona
let person = {"name": "Alice", "age": 30}

// Adding/updating values
person.email = "alice@example.com"
person["phone"] = "555-0123"
person.age = 31                  // Update existing

// Removing values
person.remove("phone")           // Remove key-value pair
// or
delete person.phone              // Alternative syntax
```

### Dictionary Operations

```sona
let person = {"name": "Alice", "age": 30, "city": "Portland"}

// Get all keys
let keys = person.keys()         // ["name", "age", "city"]

// Get all values
let values = person.values()     // ["Alice", 30, "Portland"]

// Check if key exists
let has_email = person.has_key("email")    // false
let has_name = "name" in person           // true

// Get value with default
let email = person.get("email", "unknown") // "unknown"

// Size
let count = person.length        // 3
```

### Dictionary Iteration

```sona
let person = {"name": "Alice", "age": 30, "city": "Portland"}

// Iterate over keys
for key in person.keys() {
    print("${key}: ${person[key]}")
}

// Iterate over values
for value in person.values() {
    print(value)
}

// Iterate over key-value pairs (if supported)
for key, value in person.items() {
    print("${key} = ${value}")
}
```

## Common Patterns

### Input Validation

```sona
func get_valid_number(prompt, min_val, max_val) {
    while true {
        print(prompt)
        let input = input()
        let number = parse_number(input)

        if number == null {
            print("Please enter a valid number.")
            continue
        }

        if number < min_val || number > max_val {
            print("Number must be between ${min_val} and ${max_val}.")
            continue
        }

        return number
    }
}

let age = get_valid_number("Enter your age (0-120):", 0, 120)
```

### Menu System

```sona
func show_menu() {
    while true {
        print("\n=== Main Menu ===")
        print("1. Option 1")
        print("2. Option 2")
        print("3. Option 3")
        print("4. Exit")

        let choice = parse_number(input("Choose option: "))

        if choice == 1 {
            handle_option_1()
        } else if choice == 2 {
            handle_option_2()
        } else if choice == 3 {
            handle_option_3()
        } else if choice == 4 {
            print("Goodbye!")
            break
        } else {
            print("Invalid choice. Please try again.")
        }
    }
}
```

### Data Processing

```sona
// Reading and processing data
func process_scores(scores) {
    let total = 0
    let count = scores.length
    let highest = scores[0]
    let lowest = scores[0]

    for score in scores {
        total = total + score
        if score > highest {
            highest = score
        }
        if score < lowest {
            lowest = score
        }
    }

    let average = total / count

    return {
        "average": average,
        "highest": highest,
        "lowest": lowest,
        "total": total,
        "count": count
    }
}

let test_scores = [85, 92, 78, 96, 88]
let stats = process_scores(test_scores)
print("Average: ${stats.average}")
```

### File-like Operations (Simulated)

```sona
// Simulating file operations with strings
func save_data_to_string(data) {
    let output = ""
    for item in data {
        output = output + to_string(item) + "\n"
    }
    return output
}

func load_data_from_string(data_string) {
    let lines = data_string.split("\n")
    let data = []
    for line in lines {
        if line.length > 0 {
            data = data + [line.trim()]
        }
    }
    return data
}
```

## Error Handling

### Basic Error Checking

```sona
// Check for null values
let user_input = input("Enter a number: ")
let number = parse_number(user_input)

if number == null {
    print("Error: Invalid number format")
    return
}

// Check for valid ranges
if number < 0 {
    print("Error: Number must be positive")
    return
}

// Check for empty strings
let name = input("Enter your name: ")
if name.length == 0 {
    print("Error: Name cannot be empty")
    return
}
```

### Try-Catch Pattern (if supported)

```sona
// Error handling with try-catch
try {
    let result = risky_operation()
    print("Success: ${result}")
} catch (error) {
    print("Error occurred: ${error}")
    // Handle the error gracefully
}
```

### Defensive Programming

```sona
func safe_divide(a, b) {
    if b == 0 {
        return {"error": "Division by zero", "result": null}
    }

    return {"error": null, "result": a / b}
}

let result = safe_divide(10, 3)
if result.error != null {
    print("Error: ${result.error}")
} else {
    print("Result: ${result.result}")
}
```

### Input Sanitization

```sona
func sanitize_string(input) {
    if input == null {
        return ""
    }

    // Remove leading/trailing whitespace
    let cleaned = input.trim()

    // Remove dangerous characters (example)
    cleaned = cleaned.replace("<", "")
    cleaned = cleaned.replace(">", "")

    return cleaned
}

let user_name = sanitize_string(input("Enter name: "))
```

## Quick Reference Cards

### Operator Precedence (Highest to Lowest)

1. `()` - Parentheses
2. `^` - Exponentiation
3. `* / %` - Multiplication, Division, Modulo
4. `+ -` - Addition, Subtraction
5. `< <= > >=` - Comparison
6. `== !=` - Equality
7. `&&` - Logical AND
8. `||` - Logical OR

### Common String Methods Cheat Sheet

```sona
text.length          // Get length
text.upper()         // TO UPPERCASE
text.lower()         // to lowercase
text.trim()          // Remove whitespace
text.contains("x")   // Check if contains
text.split(" ")      // Split into array
text.replace("a", "b") // Replace text
text.substring(0, 5) // Get substring
```

### Common Array Methods Cheat Sheet

```sona
arr.length           // Get length
arr[index]           // Access element
arr + [item]         // Add item (new array)
arr.push(item)       // Add to end
arr.pop()            // Remove from end
arr.contains(item)   // Check if contains
arr.slice(start, end) // Get subset
```

### Common Dictionary Methods Cheat Sheet

```sona
dict.key             // Access value
dict["key"]          // Alternative access
dict.keys()          // Get all keys
dict.values()        // Get all values
dict.has_key("key")  // Check if key exists
dict.length          // Get size
```

---

_Keep this reference handy while you code! Even experienced programmers refer to documentation regularly - it's a sign of good programming practice, not weakness._
