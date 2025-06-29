# Chapter 4: Organizing Your Code - Functions and Modules

_"Functions are like having a team of specialists. Instead of doing everything yourself, you can say 'Hey, Calculator function, add these numbers' or 'Password Validator, check if this is secure.' It's programming teamwork!"_

## Welcome to Code Organization Mastery

You've learned to make programs that think and make decisions. Now it's time to learn the art of organizing code like a professional developer. In this chapter, we'll discover how to break large problems into smaller, manageable pieces using functions and modules.

Think of this chapter as learning how to build with LEGO blocks instead of trying to carve everything from a single piece of stone. Each function is a specialized block that does one thing really well, and you can combine them to build amazing applications.

**By the end of this chapter, you'll be able to:**

-   ✅ Write custom functions that solve specific problems elegantly
-   ✅ Understand when to create functions vs. writing inline code
-   ✅ Use function parameters and return values like a pro
-   ✅ Create functions with default parameters and flexible arguments
-   ✅ Organize related functions into modules for larger projects
-   ✅ Build a comprehensive personal utility library you can use in any project

## Why Functions Matter: The "Don't Repeat Yourself" Principle

### The Problem with Repetitive Code

Let's start with a real example. Imagine you're building a program to calculate grades for different subjects:

```sona
// ❌ The repetitive way - hard to maintain
print("=== Math Grade ===")
let math_total = 95 + 87 + 92 + 88
let math_average = math_total / 4
if math_average >= 90 {
    print("Math grade: A (${math_average}%)")
} else if math_average >= 80 {
    print("Math grade: B (${math_average}%)")
} else if math_average >= 70 {
    print("Math grade: C (${math_average}%)")
} else if math_average >= 60 {
    print("Math grade: D (${math_average}%)")
} else {
    print("Math grade: F (${math_average}%)")
}

print("=== English Grade ===")
let english_total = 78 + 84 + 79 + 91
let english_average = english_total / 4
if english_average >= 90 {
    print("English grade: A (${english_average}%)")
} else if english_average >= 80 {
    print("English grade: B (${english_average}%)")
} else if english_average >= 70 {
    print("English grade: C (${english_average}%)")
} else if english_average >= 60 {
    print("English grade: D (${english_average}%)")
} else {
    print("English grade: F (${english_average}%)")
}

// ...and this pattern repeats for every subject!
```

This approach has serious problems:

1. **Lots of duplicate code** - the grading logic is copied everywhere
2. **Hard to modify** - if you want to change the grading scale, you have to update it in multiple places
3. **Error-prone** - easy to make mistakes when copying and pasting
4. **Not reusable** - can't easily use this logic in other programs

### The Function Solution: Write Once, Use Everywhere

Here's how functions solve this elegantly:

```sona
// ✅ The function way - clean and reusable
func calculate_letter_grade(scores) {
    // Calculate average
    let total = 0
    for score in scores {
        total = total + score
    }
    let average = total / scores.length

    // Determine letter grade
    let letter_grade = ""
    if average >= 90 {
        letter_grade = "A"
    } else if average >= 80 {
        letter_grade = "B"
    } else if average >= 70 {
        letter_grade = "C"
    } else if average >= 60 {
        letter_grade = "D"
    } else {
        letter_grade = "F"
    }

    return {"average": average, "letter": letter_grade}
}

// Now using the function is simple and clean
let math_scores = [95, 87, 92, 88]
let math_result = calculate_letter_grade(math_scores)
print("Math grade: ${math_result.letter} (${math_result.average}%)")

let english_scores = [78, 84, 79, 91]
let english_result = calculate_letter_grade(english_scores)
print("English grade: ${english_result.letter} (${english_result.average}%)")

let science_scores = [92, 88, 94, 96, 90]
let science_result = calculate_letter_grade(science_scores)
print("Science grade: ${science_result.letter} (${science_result.average}%)")
```

Notice how much cleaner this is! We defined the grading logic once, and now we can use it for any subject with any number of scores.

## Anatomy of a Function: Understanding the Parts

### Basic Function Structure

```sona
func function_name(parameter1, parameter2) {
    // Function body - the code that does the work
    let result = parameter1 + parameter2
    return result  // Send the answer back
}

// Using (calling) the function
let answer = function_name(5, 3)  // answer will be 8
```

Let's break this down:

-   **`func`**: The keyword that tells Sona we're defining a function
-   **`function_name`**: The name we'll use to call this function later
-   **`(parameter1, parameter2)`**: The inputs the function expects
-   **`{ }`**: The curly braces contain the function's code
-   **`return`**: Sends a result back to whoever called the function

### Functions Without Parameters

Not all functions need inputs:

```sona
func greet_user() {
    print("Welcome to our amazing app!")
    print("We're glad you're here!")
}

func get_current_timestamp() {
    return get_current_time()  // Returns current time
}

// Using them
greet_user()  // Just call it - no parameters needed
let now = get_current_timestamp()
```

### Functions Without Return Values

Some functions just do things without sending data back:

```sona
func display_welcome_banner() {
    print("*" * 50)
    print("*        WELCOME TO SONA CALCULATOR        *")
    print("*         Your Mathematical Companion      *")
    print("*" * 50)
}

func save_user_preferences(theme, language, notifications) {
    // Save settings to file (implementation details omitted)
    print("Preferences saved:")
    print("  Theme: ${theme}")
    print("  Language: ${language}")
    print("  Notifications: ${notifications}")
}

// Using them
display_welcome_banner()
save_user_preferences("dark", "english", true)
```

## Writing Your First Custom Functions

### Function 1: Text Utilities

```sona
// Function to format a name properly
func format_name(first_name, last_name) {
    // Capitalize first letter of each name, lowercase the rest
    let formatted_first = first_name.substring(0, 1).upper() + first_name.substring(1).lower()
    let formatted_last = last_name.substring(0, 1).upper() + last_name.substring(1).lower()
    return formatted_first + " " + formatted_last
}

// Function to create initials
func get_initials(first_name, last_name) {
    let first_initial = first_name.substring(0, 1).upper()
    let last_initial = last_name.substring(0, 1).upper()
    return first_initial + "." + last_initial + "."
}

// Function to validate email format (simplified)
func is_valid_email(email) {
    let has_at = email.contains("@")
    let has_dot = email.contains(".")
    let not_too_short = email.length >= 5

    return has_at && has_dot && not_too_short
}

// Testing our text utilities
let formatted = format_name("JOHN", "smith")
print("Formatted name: ${formatted}")  // "John Smith"

let initials = get_initials("Alice", "Johnson")
print("Initials: ${initials}")  // "A.J."

let email_valid = is_valid_email("user@example.com")
print("Email valid: ${email_valid}")  // true
```

### Function 2: Math Utilities

```sona
// Function to calculate compound interest
func calculate_compound_interest(principal, rate, time, compounds_per_year) {
    let base = 1 + (rate / compounds_per_year)
    let exponent = compounds_per_year * time
    let final_amount = principal * (base ^ exponent)
    let interest_earned = final_amount - principal

    return {
        "final_amount": final_amount,
        "interest_earned": interest_earned,
        "principal": principal
    }
}

// Function to determine if a number is prime
func is_prime(number) {
    if number < 2 {
        return false
    }

    for i in range(2, number) {
        if number % i == 0 {
            return false  // Found a divisor, not prime
        }
    }

    return true  // No divisors found, it's prime
}

// Function to convert temperature
func convert_temperature(temp, from_unit, to_unit) {
    // First convert to Celsius
    let celsius = 0
    if from_unit == "fahrenheit" {
        celsius = (temp - 32) * 5 / 9
    } else if from_unit == "kelvin" {
        celsius = temp - 273.15
    } else {
        celsius = temp  // Already in Celsius
    }

    // Then convert to target unit
    if to_unit == "fahrenheit" {
        return celsius * 9 / 5 + 32
    } else if to_unit == "kelvin" {
        return celsius + 273.15
    } else {
        return celsius  // Return Celsius
    }
}

// Testing our math utilities
let investment = calculate_compound_interest(1000, 0.05, 10, 12)
print("Investment result: $${investment.final_amount}")

print("Is 17 prime? ${is_prime(17)}")  // true
print("Is 20 prime? ${is_prime(20)}")  // false

let temp_f = convert_temperature(25, "celsius", "fahrenheit")
print("25°C = ${temp_f}°F")  // 77°F
```

### Function 3: Date and Time Utilities

```sona
// Function to calculate age from birth year
func calculate_age(birth_year) {
    let current_year = 2024  // In a real app, this would be dynamic
    return current_year - birth_year
}

// Function to determine day of week (simplified)
func get_day_of_week(day_number) {
    let days = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
    return days[day_number - 1]  // day_number is 1-7
}

// Function to format time in 12-hour format
func format_time_12hour(hour, minute) {
    let am_pm = "AM"
    let display_hour = hour

    if hour == 0 {
        display_hour = 12
    } else if hour > 12 {
        display_hour = hour - 12
        am_pm = "PM"
    } else if hour == 12 {
        am_pm = "PM"
    }

    let minute_str = minute
    if minute < 10 {
        minute_str = "0" + minute
    }

    return "${display_hour}:${minute_str} ${am_pm}"
}

// Testing date/time utilities
let age = calculate_age(1995)
print("Born in 1995, current age: ${age}")

let day = get_day_of_week(3)
print("Day 3 is: ${day}")  // Wednesday

let formatted_time = format_time_12hour(14, 30)
print("14:30 in 12-hour format: ${formatted_time}")  // 2:30 PM
```

## Advanced Function Techniques

### Default Parameters: Making Functions More Flexible

Sometimes you want to provide default values for parameters:

```sona
// Function with default parameters
func greet_user(name, greeting = "Hello", punctuation = "!") {
    return "${greeting}, ${name}${punctuation}"
}

// Using the function with different parameter combinations
print(greet_user("Alice"))                           // "Hello, Alice!"
print(greet_user("Bob", "Hi"))                       // "Hi, Bob!"
print(greet_user("Charlie", "Welcome", "."))         // "Welcome, Charlie."
print(greet_user("Diana", punctuation = "!!!"))      // "Hello, Diana!!!"
```

### Variable Number of Arguments

Sometimes you don't know how many arguments you'll receive:

```sona
// Function that accepts any number of numbers
func calculate_statistics(numbers...) {
    if numbers.length == 0 {
        return {"error": "No numbers provided"}
    }

    let total = 0
    let min_value = numbers[0]
    let max_value = numbers[0]

    for num in numbers {
        total = total + num
        if num < min_value {
            min_value = num
        }
        if num > max_value {
            max_value = num
        }
    }

    let average = total / numbers.length

    return {
        "count": numbers.length,
        "total": total,
        "average": average,
        "min": min_value,
        "max": max_value
    }
}

// Using with different numbers of arguments
let stats1 = calculate_statistics(10, 20, 30)
let stats2 = calculate_statistics(5, 15, 25, 35, 45, 55)
let stats3 = calculate_statistics(100)

print("Stats for [10, 20, 30]: Average = ${stats1.average}")
print("Stats for larger set: Min = ${stats2.min}, Max = ${stats2.max}")
```

### Functions That Return Functions (Advanced)

This is getting fancy, but it's useful for creating specialized functions:

```sona
// Function factory - creates customized greeting functions
func create_greeter(greeting_style) {
    if greeting_style == "formal" {
        return func(name) {
            return "Good day, ${name}. How may I assist you?"
        }
    } else if greeting_style == "casual" {
        return func(name) {
            return "Hey ${name}! What's up?"
        }
    } else if greeting_style == "professional" {
        return func(name) {
            return "Hello ${name}, welcome to our service."
        }
    } else {
        return func(name) {
            return "Hi ${name}!"
        }
    }
}

// Creating specialized greeting functions
let formal_greeter = create_greeter("formal")
let casual_greeter = create_greeter("casual")

print(formal_greeter("Dr. Smith"))  // "Good day, Dr. Smith. How may I assist you?"
print(casual_greeter("Alex"))       // "Hey Alex! What's up?"
```

## Understanding Variable Scope: Where Variables Live

### Local Scope: Variables Inside Functions

Variables created inside functions only exist within that function:

```sona
func calculate_tax(income, tax_rate) {
    let tax_amount = income * tax_rate  // This variable only exists in this function
    let after_tax = income - tax_amount

    print("Tax calculation:")
    print("  Income: $${income}")
    print("  Tax: $${tax_amount}")
    print("  After tax: $${after_tax}")

    return after_tax
}

let net_income = calculate_tax(50000, 0.25)

// ❌ This would cause an error - tax_amount doesn't exist outside the function
// print(tax_amount)
```

### Global Scope: Variables Available Everywhere

Variables created outside functions are available everywhere:

```sona
let company_name = "Acme Corp"  // Global variable
let tax_rate = 0.25             // Global variable

func generate_paycheck(employee_name, salary) {
    let gross_pay = salary / 12  // Local variable
    let tax = gross_pay * tax_rate  // Uses global tax_rate
    let net_pay = gross_pay - tax

    return {
        "company": company_name,     // Uses global company_name
        "employee": employee_name,
        "gross": gross_pay,
        "tax": tax,
        "net": net_pay
    }
}

let paycheck = generate_paycheck("Alice Johnson", 60000)
print("${paycheck.company} paycheck for ${paycheck.employee}")
print("Net pay: $${paycheck.net}")
```

### Best Practices for Scope

1. **Keep variables as local as possible** - easier to debug and understand
2. **Use global variables sparingly** - only for truly global configuration
3. **Pass data through parameters** instead of relying on global variables
4. **Return values explicitly** rather than modifying global state

```sona
// ✅ Good: Clear parameter passing
func calculate_discount(price, customer_type) {
    let discount_rate = 0
    if customer_type == "premium" {
        discount_rate = 0.15
    } else if customer_type == "regular" {
        discount_rate = 0.05
    }

    return price * (1 - discount_rate)
}

// ❌ Not as good: Relies on global state
let global_discount_rate = 0.10
func calculate_discount_global(price) {
    return price * (1 - global_discount_rate)  // What if global_discount_rate changes?
}
```

## Building Your Personal Utility Library

Now let's create a comprehensive utility library that you can use in all your future projects:

### Part 1: String Utilities Module

```sona
// string_utils.sona - String manipulation utilities

func title_case(text) {
    // Convert "hello world" to "Hello World"
    let words = text.split(" ")
    let title_words = []

    for word in words {
        if word.length > 0 {
            let title_word = word.substring(0, 1).upper() + word.substring(1).lower()
            title_words = title_words + [title_word]
        }
    }

    return title_words.join(" ")
}

func slug_from_title(title) {
    // Convert "My Blog Post Title!" to "my-blog-post-title"
    let clean = title.lower()
    let allowed_chars = "abcdefghijklmnopqrstuvwxyz0123456789 "
    let filtered = ""

    for char in clean {
        if allowed_chars.contains(char) {
            filtered = filtered + char
        }
    }

    return filtered.trim().replace(" ", "-")
}

func truncate_text(text, max_length, suffix = "...") {
    if text.length <= max_length {
        return text
    }

    let truncated = text.substring(0, max_length - suffix.length)
    return truncated + suffix
}

func count_words(text) {
    let words = text.trim().split(" ")
    let non_empty_words = []

    for word in words {
        if word.length > 0 {
            non_empty_words = non_empty_words + [word]
        }
    }

    return non_empty_words.length
}

func mask_sensitive_data(text, visible_chars = 4) {
    if text.length <= visible_chars {
        return "*" * text.length
    }

    let visible_part = text.substring(text.length - visible_chars)
    let mask_length = text.length - visible_chars
    return "*" * mask_length + visible_part
}

// Example usage of string utilities
print("Title case: " + title_case("hello world programming"))
print("Slug: " + slug_from_title("My Amazing Blog Post!"))
print("Truncated: " + truncate_text("This is a very long text that needs truncating", 20))
print("Word count: " + count_words("Hello world, this is a test"))
print("Masked card: " + mask_sensitive_data("4532123456789012"))
```

### Part 2: Math Utilities Module

```sona
// math_utils.sona - Mathematical utilities

func factorial(n) {
    if n <= 1 {
        return 1
    }

    let result = 1
    for i in range(2, n + 1) {
        result = result * i
    }
    return result
}

func fibonacci(n) {
    if n <= 0 {
        return []
    } else if n == 1 {
        return [0]
    } else if n == 2 {
        return [0, 1]
    }

    let sequence = [0, 1]
    for i in range(2, n) {
        let next_num = sequence[i - 1] + sequence[i - 2]
        sequence = sequence + [next_num]
    }

    return sequence
}

func greatest_common_divisor(a, b) {
    while b != 0 {
        let temp = b
        b = a % b
        a = temp
    }
    return a
}

func least_common_multiple(a, b) {
    return (a * b) / greatest_common_divisor(a, b)
}

func is_perfect_number(n) {
    if n <= 1 {
        return false
    }

    let divisor_sum = 1  // 1 is always a divisor
    for i in range(2, n / 2 + 1) {
        if n % i == 0 {
            divisor_sum = divisor_sum + i
        }
    }

    return divisor_sum == n
}

func prime_factors(n) {
    let factors = []
    let divisor = 2

    while divisor * divisor <= n {
        while n % divisor == 0 {
            factors = factors + [divisor]
            n = n / divisor
        }
        divisor = divisor + 1
    }

    if n > 1 {
        factors = factors + [n]
    }

    return factors
}

// Example usage of math utilities
print("Factorial of 5: " + factorial(5))
print("Fibonacci sequence (10): " + fibonacci(10))
print("GCD of 48 and 18: " + greatest_common_divisor(48, 18))
print("LCM of 12 and 8: " + least_common_multiple(12, 8))
print("Is 28 perfect? " + is_perfect_number(28))
print("Prime factors of 60: " + prime_factors(60))
```

### Part 3: Validation Utilities Module

```sona
// validation_utils.sona - Input validation utilities

func validate_email(email) {
    // Basic email validation
    let result = {
        "valid": false,
        "errors": []
    }

    if email.length == 0 {
        result.errors = result.errors + ["Email cannot be empty"]
        return result
    }

    if !email.contains("@") {
        result.errors = result.errors + ["Email must contain @ symbol"]
    }

    if email.count("@") != 1 {
        result.errors = result.errors + ["Email must contain exactly one @ symbol"]
    }

    let parts = email.split("@")
    if parts.length == 2 {
        let local_part = parts[0]
        let domain_part = parts[1]

        if local_part.length == 0 {
            result.errors = result.errors + ["Email local part cannot be empty"]
        }

        if domain_part.length == 0 {
            result.errors = result.errors + ["Email domain cannot be empty"]
        }

        if !domain_part.contains(".") {
            result.errors = result.errors + ["Email domain must contain a dot"]
        }
    }

    result.valid = result.errors.length == 0
    return result
}

func validate_password(password) {
    let result = {
        "valid": false,
        "errors": [],
        "strength": "weak"
    }

    if password.length < 8 {
        result.errors = result.errors + ["Password must be at least 8 characters"]
    }

    let has_upper = false
    let has_lower = false
    let has_number = false
    let has_special = false

    for char in password {
        if char >= "A" && char <= "Z" {
            has_upper = true
        } else if char >= "a" && char <= "z" {
            has_lower = true
        } else if char >= "0" && char <= "9" {
            has_number = true
        } else {
            has_special = true
        }
    }

    if !has_upper {
        result.errors = result.errors + ["Password must contain uppercase letters"]
    }

    if !has_lower {
        result.errors = result.errors + ["Password must contain lowercase letters"]
    }

    if !has_number {
        result.errors = result.errors + ["Password must contain numbers"]
    }

    // Determine strength
    let criteria_met = 0
    if password.length >= 8 { criteria_met = criteria_met + 1 }
    if has_upper { criteria_met = criteria_met + 1 }
    if has_lower { criteria_met = criteria_met + 1 }
    if has_number { criteria_met = criteria_met + 1 }
    if has_special { criteria_met = criteria_met + 1 }

    if criteria_met >= 5 {
        result.strength = "strong"
    } else if criteria_met >= 3 {
        result.strength = "medium"
    }

    result.valid = result.errors.length == 0
    return result
}

func validate_phone_number(phone) {
    // Remove common formatting characters
    let cleaned = phone.replace("-", "").replace(" ", "").replace("(", "").replace(")", "")

    let result = {
        "valid": false,
        "formatted": "",
        "errors": []
    }

    if cleaned.length != 10 {
        result.errors = result.errors + ["Phone number must be 10 digits"]
        return result
    }

    // Check if all characters are digits
    for char in cleaned {
        if char < "0" || char > "9" {
            result.errors = result.errors + ["Phone number must contain only digits"]
            return result
        }
    }

    // Format as (XXX) XXX-XXXX
    result.formatted = "(${cleaned.substring(0, 3)}) ${cleaned.substring(3, 6)}-${cleaned.substring(6, 10)}"
    result.valid = true
    return result
}

// Example usage of validation utilities
let email_check = validate_email("user@example.com")
print("Email valid: ${email_check.valid}")

let password_check = validate_password("MySecure123!")
print("Password strength: ${password_check.strength}")

let phone_check = validate_phone_number("555-123-4567")
print("Phone formatted: ${phone_check.formatted}")
```

### Part 4: Data Utilities Module

```sona
// data_utils.sona - Data manipulation utilities

func remove_duplicates(array) {
    let unique_items = []

    for item in array {
        let already_exists = false
        for existing in unique_items {
            if item == existing {
                already_exists = true
                break
            }
        }

        if !already_exists {
            unique_items = unique_items + [item]
        }
    }

    return unique_items
}

func sort_array(array, ascending = true) {
    // Simple bubble sort (not efficient for large arrays, but works for learning)
    let sorted_array = array  // Make a copy
    let n = sorted_array.length

    for i in range(0, n - 1) {
        for j in range(0, n - i - 1) {
            let should_swap = false

            if ascending {
                should_swap = sorted_array[j] > sorted_array[j + 1]
            } else {
                should_swap = sorted_array[j] < sorted_array[j + 1]
            }

            if should_swap {
                let temp = sorted_array[j]
                sorted_array[j] = sorted_array[j + 1]
                sorted_array[j + 1] = temp
            }
        }
    }

    return sorted_array
}

func group_by_property(array, property_name) {
    let groups = {}

    for item in array {
        let key = item[property_name]

        if groups[key] == null {
            groups[key] = []
        }

        groups[key] = groups[key] + [item]
    }

    return groups
}

func filter_array(array, condition_func) {
    let filtered = []

    for item in array {
        if condition_func(item) {
            filtered = filtered + [item]
        }
    }

    return filtered
}

func map_array(array, transform_func) {
    let mapped = []

    for item in array {
        mapped = mapped + [transform_func(item)]
    }

    return mapped
}

func find_min_max(array) {
    if array.length == 0 {
        return {"error": "Array is empty"}
    }

    let min_val = array[0]
    let max_val = array[0]

    for item in array {
        if item < min_val {
            min_val = item
        }
        if item > max_val {
            max_val = item
        }
    }

    return {"min": min_val, "max": max_val}
}

// Example usage of data utilities
let numbers = [3, 1, 4, 1, 5, 9, 2, 6, 5]
print("Original: " + numbers)
print("Unique: " + remove_duplicates(numbers))
print("Sorted: " + sort_array(numbers))

let students = [
    {"name": "Alice", "grade": "A", "age": 20},
    {"name": "Bob", "grade": "B", "age": 19},
    {"name": "Charlie", "grade": "A", "age": 21}
]

let by_grade = group_by_property(students, "grade")
print("Grouped by grade: " + by_grade)

let min_max = find_min_max(numbers)
print("Min: ${min_max.min}, Max: ${min_max.max}")
```

## Project: Complete Personal Utility Library

Let's combine all our utilities into a comprehensive library with a demo application:

```sona
// personal_utilities.sona - Complete utility library demonstration

// Import all our utility modules (in a real Sona program with modules)
// import string_utils
// import math_utils
// import validation_utils
// import data_utils

func main() {
    print("🛠️  Personal Utility Library Demo 🛠️")
    print("=" * 50)

    // String utilities demo
    print("\n📝 String Utilities:")
    let sample_text = "hello world programming"
    print("Original: '${sample_text}'")
    print("Title case: '${title_case(sample_text)}'")
    print("Slug: '${slug_from_title(sample_text + "!")}'")
    print("Truncated: '${truncate_text("This is a very long sentence that needs to be shortened", 25)}'")
    print("Word count: ${count_words("The quick brown fox jumps over the lazy dog")}")
    print("Masked: '${mask_sensitive_data("1234567890123456", 4)}'")

    // Math utilities demo
    print("\n🔢 Math Utilities:")
    print("Factorial of 6: ${factorial(6)}")
    print("First 8 Fibonacci numbers: ${fibonacci(8)}")
    print("GCD of 56 and 42: ${greatest_common_divisor(56, 42)}")
    print("Is 496 a perfect number? ${is_perfect_number(496)}")
    print("Prime factors of 84: ${prime_factors(84)}")

    // Validation utilities demo
    print("\n✅ Validation Utilities:")
    let test_email = "user@example.com"
    let email_result = validate_email(test_email)
    print("Email '${test_email}' is valid: ${email_result.valid}")

    let test_password = "SecureP@ss123"
    let password_result = validate_password(test_password)
    print("Password strength: ${password_result.strength}")

    let test_phone = "555-123-4567"
    let phone_result = validate_phone_number(test_phone)
    print("Phone formatted: ${phone_result.formatted}")

    // Data utilities demo
    print("\n📊 Data Utilities:")
    let sample_data = [5, 2, 8, 2, 1, 9, 5, 3]
    print("Original data: ${sample_data}")
    print("Unique values: ${remove_duplicates(sample_data)}")
    print("Sorted ascending: ${sort_array(sample_data)}")
    print("Sorted descending: ${sort_array(sample_data, false)}")

    let min_max_result = find_min_max(sample_data)
    print("Min: ${min_max_result.min}, Max: ${min_max_result.max}")

    // Interactive utility tester
    run_interactive_tester()
}

func run_interactive_tester() {
    print("\n" + "=" * 50)
    print("🎮 Interactive Utility Tester")
    print("=" * 50)

    let running = true

    while running {
        print("\nChoose a utility to test:")
        print("1. 📝 String utilities")
        print("2. 🔢 Math utilities")
        print("3. ✅ Validation utilities")
        print("4. 📊 Data utilities")
        print("5. 🚪 Exit")

        let choice = parse_number(input())

        if choice == 1 {
            test_string_utilities()
        } else if choice == 2 {
            test_math_utilities()
        } else if choice == 3 {
            test_validation_utilities()
        } else if choice == 4 {
            test_data_utilities()
        } else if choice == 5 {
            running = false
            print("👋 Thanks for testing the utilities!")
        } else {
            print("❌ Invalid choice. Please select 1-5.")
        }
    }
}

func test_string_utilities() {
    print("\n📝 String Utilities Tester")
    print("Enter some text to manipulate:")
    let text = input()

    print("\nResults:")
    print("Title case: '${title_case(text)}'")
    print("Slug: '${slug_from_title(text)}'")
    print("Truncated (20 chars): '${truncate_text(text, 20)}'")
    print("Word count: ${count_words(text)}")
    print("Masked (show last 3): '${mask_sensitive_data(text, 3)}'")
}

func test_math_utilities() {
    print("\n🔢 Math Utilities Tester")
    print("Enter a number:")
    let num = parse_number(input())

    print("\nResults:")
    print("Factorial: ${factorial(num)}")
    print("Is prime? ${is_prime(num)}")
    print("Is perfect? ${is_perfect_number(num)}")

    if num <= 20 {
        print("Prime factors: ${prime_factors(num)}")
    } else {
        print("Prime factors: (too large to display)")
    }

    if num <= 15 {
        print("Fibonacci sequence: ${fibonacci(num)}")
    } else {
        print("Fibonacci sequence: (too large to display)")
    }
}

func test_validation_utilities() {
    print("\n✅ Validation Utilities Tester")
    print("What would you like to validate?")
    print("1. Email address")
    print("2. Password")
    print("3. Phone number")

    let choice = parse_number(input())

    if choice == 1 {
        print("Enter an email address:")
        let email = input()
        let result = validate_email(email)
        print("Valid: ${result.valid}")
        if !result.valid {
            print("Errors: ${result.errors}")
        }
    } else if choice == 2 {
        print("Enter a password:")
        let password = input()
        let result = validate_password(password)
        print("Valid: ${result.valid}")
        print("Strength: ${result.strength}")
        if !result.valid {
            print("Errors: ${result.errors}")
        }
    } else if choice == 3 {
        print("Enter a phone number:")
        let phone = input()
        let result = validate_phone_number(phone)
        print("Valid: ${result.valid}")
        if result.valid {
            print("Formatted: ${result.formatted}")
        } else {
            print("Errors: ${result.errors}")
        }
    }
}

func test_data_utilities() {
    print("\n📊 Data Utilities Tester")
    print("Enter numbers separated by spaces (e.g., '5 2 8 2 1 9'):")
    let input_text = input()
    let number_strings = input_text.split(" ")
    let numbers = []

    for num_str in number_strings {
        numbers = numbers + [parse_number(num_str)]
    }

    print("\nResults:")
    print("Original: ${numbers}")
    print("Unique: ${remove_duplicates(numbers)}")
    print("Sorted: ${sort_array(numbers)}")
    print("Reverse sorted: ${sort_array(numbers, false)}")

    let stats = find_min_max(numbers)
    print("Min: ${stats.min}, Max: ${stats.max}")
}

// Run the demo
main()
```

## Best Practices for Writing Functions

### 1. Single Responsibility Principle

Each function should do one thing well:

```sona
// ✅ Good: Each function has a single, clear purpose
func calculate_area(length, width) {
    return length * width
}

func format_currency(amount) {
    return "$" + amount.to_string(2)
}

func send_email(recipient, subject, body) {
    // Email sending logic
}

// ❌ Not as good: Function tries to do too many things
func process_order(items, customer_email, discount_code) {
    // Calculates total
    // Applies discount
    // Formats receipt
    // Sends email
    // Updates inventory
    // Logs transaction
    // Too many responsibilities!
}
```

### 2. Descriptive Function Names

Function names should clearly describe what they do:

```sona
// ✅ Good: Clear, descriptive names
func calculate_monthly_payment(principal, interest_rate, years)
func validate_credit_card_number(card_number)
func send_password_reset_email(user_email)

// ❌ Not as good: Vague or abbreviated names
func calc(p, r, y)  // What does this calculate?
func validate(num)  // Validate what?
func send(email)    // Send what?
```

### 3. Consistent Parameter Order

Establish conventions for parameter order:

```sona
// ✅ Good: Consistent patterns
func convert_temperature(value, from_unit, to_unit)
func convert_currency(amount, from_currency, to_currency)
func convert_distance(length, from_unit, to_unit)

// Common pattern: (data, from, to) or (subject, action, options)
```

### 4. Document Your Functions

Add comments explaining what functions do, especially for complex ones:

```sona
/**
 * Calculates the monthly payment for a loan using the standard formula
 * @param principal - The loan amount (e.g., 250000 for $250k house)
 * @param annual_rate - Annual interest rate as decimal (e.g., 0.045 for 4.5%)
 * @param years - Loan term in years (e.g., 30 for 30-year mortgage)
 * @returns Monthly payment amount
 */
func calculate_monthly_payment(principal, annual_rate, years) {
    let monthly_rate = annual_rate / 12
    let num_payments = years * 12

    if annual_rate == 0 {
        return principal / num_payments  // Simple division for 0% interest
    }

    let factor = (1 + monthly_rate) ^ num_payments
    return principal * (monthly_rate * factor) / (factor - 1)
}
```

## Chapter 4 Summary

Congratulations! You've learned how to organize code like a professional developer. Functions are one of the most important concepts in programming, and you now understand how to use them effectively.

### Key Concepts Mastered

✅ **Function Definition**: Creating reusable code blocks with clear purposes
✅ **Parameters and Return Values**: Passing data in and getting results back
✅ **Default Parameters**: Making functions flexible with optional arguments
✅ **Variable Scope**: Understanding where variables can be accessed
✅ **Function Organization**: Grouping related functions into logical modules
✅ **Best Practices**: Writing clean, maintainable, and reusable code

### Skills You Can Now Demonstrate

-   Write functions that solve specific problems elegantly
-   Choose appropriate parameter designs for flexibility
-   Organize related functions into coherent modules
-   Debug scope-related issues in your code
-   Create reusable utility libraries for common tasks
-   Document functions clearly for future use and collaboration

### Real Projects You Built

-   **Complete Utility Library**: String, math, validation, and data utilities
-   **Interactive Testing System**: User-friendly interface for testing utilities
-   **Modular Code Organization**: Professional-style code structure
-   **Comprehensive Examples**: Real-world applications of function concepts

### Professional Skills Developed

-   **Code Reusability**: Writing functions that can be used across multiple projects
-   **Modular Design**: Breaking complex problems into manageable pieces
-   **API Design**: Creating function interfaces that are intuitive to use
-   **Documentation**: Explaining code functionality clearly
-   **Testing Strategy**: Building systems to verify function behavior

## Advanced Practice Challenges

Ready to push your function skills further? Try these challenges:

### Challenge 1: Advanced Calculator Library

Create a mathematical library with:

-   Complex number operations
-   Matrix operations (add, multiply, determinant)
-   Statistical functions (mean, median, mode, standard deviation)
-   Graphing utilities (generate data points for functions)
-   Unit conversion system (length, weight, temperature, area, volume)

### Challenge 2: Text Processing Suite

Build a comprehensive text processing library:

-   Language detection (basic pattern matching)
-   Sentiment analysis (positive/negative word counting)
-   Text summarization (extract key sentences)
-   Markdown to HTML conversion
-   CSV parsing and generation
-   Template system (variable substitution)

### Challenge 3: Data Analysis Toolkit

Develop a data analysis library:

-   CSV file reading and writing
-   Data cleaning functions (remove duplicates, handle missing values)
-   Sorting and filtering with multiple criteria
-   Grouping and aggregation functions
-   Basic charting (ASCII charts for terminal output)
-   Report generation

## Looking Ahead to Chapter 5

In the next chapter, "Data Structures - Arrays and Dictionaries," we'll learn how to work with collections of data effectively. You'll discover:

-   Arrays and lists for ordered data collections
-   Dictionaries for key-value relationships
-   Sona's unified property access system
-   Performance considerations for different data structures
-   Building a complete personal media library application
-   Advanced data manipulation techniques

### Before Moving On - Self-Check

Make sure you can confidently:

1. **Write functions** that take parameters and return appropriate values
2. **Choose between** writing a function vs. inline code based on reusability needs
3. **Understand scope rules** and can predict where variables are accessible
4. **Organize code** into logical modules with related functionality
5. **Debug function-related errors** including scope and parameter issues
6. **Document functions** clearly for future reference and collaboration

### Your Programming Journey Progress

🎉 **Major Milestone Achieved**: You now write code like a professional developer!

You've learned the fundamental skill that separates beginner programmers from professional developers: **code organization**. You can now:

-   Break complex problems into manageable functions
-   Write reusable code that saves time and reduces errors
-   Organize code into logical, maintainable structures
-   Create libraries that can be used across multiple projects
-   Think in terms of APIs and interfaces

This is a huge step forward. Many programmers work for years without mastering proper function design and code organization. You now have these skills from the beginning, which will make everything else much easier and more enjoyable.

**Ready for Chapter 5?** Let's learn how to manage collections of data like a pro!

---

_"Functions are the LEGO blocks of programming. Once you master them, you can build anything your imagination can conceive!"_ - Andre
