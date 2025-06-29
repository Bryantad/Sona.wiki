# Chapter 8: Testing and Debugging Your Sona Code

_Andre's Note: When I was developing Sona itself, I learned that good testing isn't just about finding bugs - it's about building confidence. Every test you write is a safety net that lets you make changes fearlessly. This chapter will teach you my approach to testing and debugging, the same techniques I use to ensure Sona itself is reliable._

## Learning Objectives

By the end of this chapter, you will:

-   [ ] Write comprehensive unit tests for your functions and classes
-   [ ] Use Andre's systematic debugging methodology
-   [ ] Implement test-driven development (TDD) practices
-   [ ] Create professional-grade validation systems
-   [ ] Build debugging tools and utilities
-   [ ] Apply testing strategies to real-world applications

## Visual Chapter Map

```
Testing & Debugging Journey
├── Testing Fundamentals
│   ├── Unit tests
│   ├── Integration tests
│   └── Test organization
├── Andre's Debugging Method
│   ├── Systematic problem-solving
│   ├── Debugging tools
│   └── Common pitfall patterns
├── Test-Driven Development
│   ├── Red-Green-Refactor cycle
│   ├── Design through tests
│   └── Confidence building
├── Professional Validation
│   ├── Input validation
│   ├── Error reporting
│   └── Robustness testing
└── Real-World Application
    └── Testing the Expense Tracker
```

## Andre's Testing Philosophy

_"I've seen too many brilliant programs fail because of small, preventable bugs. Testing isn't about being paranoid - it's about being professional. When you write tests, you're not just checking if your code works; you're documenting how it should behave and creating a safety net for future changes."_

### The Confidence Factor

```sona
// Without tests: You make a change and hope it works
func calculate_total(items) {
    let total = 0
    for item in items {
        total = total + item.price
    }
    return total
}

// With tests: You make a change and KNOW it works
class TestCalculateTotal {
    func test_empty_list() {
        let items = []
        let result = calculate_total(items)
        assert(result == 0, "Empty list should return 0")
    }

    func test_single_item() {
        let items = [{"price": 10.50}]
        let result = calculate_total(items)
        assert(result == 10.50, "Single item should return item price")
    }

    func test_multiple_items() {
        let items = [
            {"price": 10.50},
            {"price": 25.75},
            {"price": 5.25}
        ]
        let result = calculate_total(items)
        assert(result == 41.50, "Multiple items should sum correctly")
    }

    func run_all_tests() {
        print("Running calculate_total tests...")

        try {
            self.test_empty_list()
            print("✅ Empty list test passed")
        } catch (error) {
            print("❌ Empty list test failed: " + error.message)
        }

        try {
            self.test_single_item()
            print("✅ Single item test passed")
        } catch (error) {
            print("❌ Single item test failed: " + error.message)
        }

        try {
            self.test_multiple_items()
            print("✅ Multiple items test passed")
        } catch (error) {
            print("❌ Multiple items test failed: " + error.message)
        }
    }
}

// Custom assertion function
func assert(condition, message) {
    if !condition {
        throw {"message": "Assertion failed: " + message}
    }
}
```

## Building a Testing Framework

_Let's create a simple but powerful testing framework for Sona:_

```sona
class TestSuite {
    func init(name) {
        self.name = name
        self.tests = []
        self.setup_function = null
        self.teardown_function = null
        self.passed = 0
        self.failed = 0
        self.errors = []
    }

    func add_test(test_name, test_function) {
        self.tests = self.tests + [{
            "name": test_name,
            "function": test_function
        }]
    }

    func set_setup(setup_function) {
        self.setup_function = setup_function
    }

    func set_teardown(teardown_function) {
        self.teardown_function = teardown_function
    }

    func run_all_tests() {
        print("\n🧪 Running Test Suite: " + self.name)
        print("=" * 50)

        self.passed = 0
        self.failed = 0
        self.errors = []

        for test in self.tests {
            self.run_single_test(test)
        }

        self.print_summary()
        return self.failed == 0
    }

    func run_single_test(test) {
        print("Running: " + test.name + "...")

        try {
            // Run setup if provided
            if self.setup_function != null {
                self.setup_function()
            }

            // Run the actual test
            test.function()

            print("✅ " + test.name + " PASSED")
            self.passed = self.passed + 1

        } catch (error) {
            print("❌ " + test.name + " FAILED: " + error.message)
            self.failed = self.failed + 1
            self.errors = self.errors + [{
                "test": test.name,
                "error": error.message
            }]
        } finally {
            // Run teardown if provided
            if self.teardown_function != null {
                try {
                    self.teardown_function()
                } catch (teardown_error) {
                    print("⚠️  Teardown failed for " + test.name + ": " + teardown_error.message)
                }
            }
        }
    }

    func print_summary() {
        print("\n📊 Test Summary:")
        print("Passed: " + self.passed)
        print("Failed: " + self.failed)
        print("Total:  " + (self.passed + self.failed))

        if self.failed > 0 {
            print("\n❌ Failed Tests:")
            for error in self.errors {
                print("  " + error.test + ": " + error.error)
            }
        }

        if self.failed == 0 {
            print("\n🎉 All tests passed!")
        }

        print("=" * 50 + "\n")
    }
}

// Enhanced assertion functions
class Assertions {
    func assert_equals(actual, expected, message) {
        if actual != expected {
            throw {
                "message": message + " | Expected: " + expected + ", Got: " + actual
            }
        }
    }

    func assert_not_equals(actual, not_expected, message) {
        if actual == not_expected {
            throw {
                "message": message + " | Expected NOT to be: " + not_expected
            }
        }
    }

    func assert_true(condition, message) {
        if !condition {
            throw {"message": message + " | Expected: true, Got: false"}
        }
    }

    func assert_false(condition, message) {
        if condition {
            throw {"message": message + " | Expected: false, Got: true"}
        }
    }

    func assert_null(value, message) {
        if value != null {
            throw {"message": message + " | Expected: null, Got: " + value}
        }
    }

    func assert_not_null(value, message) {
        if value == null {
            throw {"message": message + " | Expected: not null, Got: null"}
        }
    }

    func assert_array_length(array, expected_length, message) {
        if array.length != expected_length {
            throw {
                "message": message + " | Expected length: " + expected_length +
                          ", Got: " + array.length
            }
        }
    }

    func assert_contains(array, item, message) {
        let found = false
        for element in array {
            if element == item {
                found = true
                break
            }
        }

        if !found {
            throw {
                "message": message + " | Array does not contain: " + item
            }
        }
    }

    func assert_throws(function, expected_error_message, message) {
        let error_thrown = false
        let actual_error = ""

        try {
            function()
        } catch (error) {
            error_thrown = true
            actual_error = error.message
        }

        if !error_thrown {
            throw {"message": message + " | Expected function to throw an error"}
        }

        if expected_error_message != null && actual_error != expected_error_message {
            throw {
                "message": message + " | Expected error: '" + expected_error_message +
                          "', Got: '" + actual_error + "'"
            }
        }
    }
}
```

## Testing Real-World Code: Bank Account Example

_Let's apply our testing framework to a real class:_

```sona
// The class we want to test
class BankAccount {
    func init(owner, initial_balance) {
        if initial_balance < 0 {
            throw {"message": "Initial balance cannot be negative"}
        }

        self.owner = owner
        self.balance = initial_balance
        self.transactions = []
    }

    func deposit(amount) {
        if amount <= 0 {
            throw {"message": "Deposit amount must be positive"}
        }

        self.balance = self.balance + amount
        self.transactions = self.transactions + [{
            "type": "deposit",
            "amount": amount,
            "balance_after": self.balance,
            "timestamp": get_current_timestamp()
        }]

        return self.balance
    }

    func withdraw(amount) {
        if amount <= 0 {
            throw {"message": "Withdrawal amount must be positive"}
        }

        if amount > self.balance {
            throw {"message": "Insufficient funds"}
        }

        self.balance = self.balance - amount
        self.transactions = self.transactions + [{
            "type": "withdrawal",
            "amount": amount,
            "balance_after": self.balance,
            "timestamp": get_current_timestamp()
        }]

        return self.balance
    }

    func get_balance() {
        return self.balance
    }

    func get_transaction_history() {
        return self.transactions
    }
}

// Comprehensive test suite
class BankAccountTests {
    func init() {
        self.suite = TestSuite("BankAccount")
        self.assert = Assertions()
        self.test_account = null

        self.setup_all_tests()
    }

    func setup_all_tests() {
        // Setup function runs before each test
        self.suite.set_setup(func() {
            self.test_account = BankAccount("Test User", 100.0)
        })

        // Add all test methods
        self.suite.add_test("Constructor with valid balance", func() {
            self.test_constructor_valid()
        })

        self.suite.add_test("Constructor with negative balance", func() {
            self.test_constructor_negative()
        })

        self.suite.add_test("Valid deposit", func() {
            self.test_deposit_valid()
        })

        self.suite.add_test("Invalid deposit - zero amount", func() {
            self.test_deposit_zero()
        })

        self.suite.add_test("Invalid deposit - negative amount", func() {
            self.test_deposit_negative()
        })

        self.suite.add_test("Valid withdrawal", func() {
            self.test_withdraw_valid()
        })

        self.suite.add_test("Withdrawal with insufficient funds", func() {
            self.test_withdraw_insufficient_funds()
        })

        self.suite.add_test("Transaction history tracking", func() {
            self.test_transaction_history()
        })

        self.suite.add_test("Multiple operations", func() {
            self.test_multiple_operations()
        })
    }

    func test_constructor_valid() {
        let account = BankAccount("Alice", 50.0)
        self.assert.assert_equals(account.owner, "Alice", "Owner should be set correctly")
        self.assert.assert_equals(account.get_balance(), 50.0, "Initial balance should be set")
        self.assert.assert_array_length(account.get_transaction_history(), 0, "No initial transactions")
    }

    func test_constructor_negative() {
        self.assert.assert_throws(
            func() { BankAccount("Bob", -10.0) },
            "Initial balance cannot be negative",
            "Should reject negative initial balance"
        )
    }

    func test_deposit_valid() {
        let new_balance = self.test_account.deposit(25.0)
        self.assert.assert_equals(new_balance, 125.0, "Should return new balance")
        self.assert.assert_equals(self.test_account.get_balance(), 125.0, "Balance should be updated")

        let history = self.test_account.get_transaction_history()
        self.assert.assert_array_length(history, 1, "Should have one transaction")
        self.assert.assert_equals(history[0].type, "deposit", "Transaction type should be deposit")
        self.assert.assert_equals(history[0].amount, 25.0, "Transaction amount should match")
    }

    func test_deposit_zero() {
        self.assert.assert_throws(
            func() { self.test_account.deposit(0) },
            "Deposit amount must be positive",
            "Should reject zero deposit"
        )
    }

    func test_deposit_negative() {
        self.assert.assert_throws(
            func() { self.test_account.deposit(-10) },
            "Deposit amount must be positive",
            "Should reject negative deposit"
        )
    }

    func test_withdraw_valid() {
        let new_balance = self.test_account.withdraw(30.0)
        self.assert.assert_equals(new_balance, 70.0, "Should return new balance")
        self.assert.assert_equals(self.test_account.get_balance(), 70.0, "Balance should be updated")

        let history = self.test_account.get_transaction_history()
        self.assert.assert_array_length(history, 1, "Should have one transaction")
        self.assert.assert_equals(history[0].type, "withdrawal", "Transaction type should be withdrawal")
    }

    func test_withdraw_insufficient_funds() {
        self.assert.assert_throws(
            func() { self.test_account.withdraw(150.0) },
            "Insufficient funds",
            "Should reject withdrawal exceeding balance"
        )
    }

    func test_transaction_history() {
        self.test_account.deposit(50.0)
        self.test_account.withdraw(25.0)
        self.test_account.deposit(10.0)

        let history = self.test_account.get_transaction_history()
        self.assert.assert_array_length(history, 3, "Should have three transactions")

        // Check sequence
        self.assert.assert_equals(history[0].balance_after, 150.0, "First transaction balance")
        self.assert.assert_equals(history[1].balance_after, 125.0, "Second transaction balance")
        self.assert.assert_equals(history[2].balance_after, 135.0, "Third transaction balance")
    }

    func test_multiple_operations() {
        // Simulate realistic account usage
        self.test_account.deposit(200.0)  // Balance: 300
        self.test_account.withdraw(50.0)   // Balance: 250
        self.test_account.deposit(75.0)    // Balance: 325
        self.test_account.withdraw(100.0)  // Balance: 225

        self.assert.assert_equals(self.test_account.get_balance(), 225.0, "Final balance should be correct")

        let history = self.test_account.get_transaction_history()
        self.assert.assert_array_length(history, 4, "Should have four transactions")

        // Verify final balance matches last transaction
        let last_transaction = history[history.length - 1]
        self.assert.assert_equals(last_transaction.balance_after, 225.0, "Last transaction balance should match")
    }

    func run_tests() {
        return self.suite.run_all_tests()
    }
}

// Run the tests
let bank_tests = BankAccountTests()
bank_tests.run_tests()
```

## Andre's Systematic Debugging Method

_"Debugging is like being a detective. You need to gather evidence, form hypotheses, and test them systematically. Random code changes are the enemy of good debugging."_

### The LOCATE Method

**L** - **Listen** to the error messages
**O** - **Observe** the symptoms
**C** - **Create** a minimal reproduction
**A** - **Analyze** the data flow
**T** - **Test** your hypotheses
**E** - **Eliminate** the root cause

```sona
class DebugHelper {
    func init() {
        self.debug_mode = true
        self.log_entries = []
    }

    func debug_log(message, data) {
        if self.debug_mode {
            let entry = {
                "timestamp": get_current_timestamp(),
                "message": message,
                "data": data
            }

            self.log_entries = self.log_entries + [entry]
            print("DEBUG: " + message + " | Data: " + self.stringify_data(data))
        }
    }

    func stringify_data(data) {
        if data == null {
            return "null"
        } else if typeof(data) == "string" {
            return '"' + data + '"'
        } else if typeof(data) == "array" {
            return "[" + data.length + " items]"
        } else if typeof(data) == "dictionary" {
            return "{" + data.keys().length + " keys}"
        } else {
            return data.toString()
        }
    }

    func trace_function_call(function_name, parameters) {
        self.debug_log("ENTER: " + function_name, parameters)
    }

    func trace_function_exit(function_name, return_value) {
        self.debug_log("EXIT: " + function_name, return_value)
    }

    func trace_variable_change(variable_name, old_value, new_value) {
        self.debug_log("CHANGE: " + variable_name, {
            "old": old_value,
            "new": new_value
        })
    }

    func assert_invariant(condition, message) {
        if !condition {
            self.debug_log("INVARIANT VIOLATION: " + message, null)
            throw {"message": "Invariant violation: " + message}
        }
    }

    func dump_debug_log(filename) {
        let log_content = "Debug Log Generated: " + get_current_timestamp() + "\n"
        log_content = log_content + "=" * 60 + "\n\n"

        for entry in self.log_entries {
            log_content = log_content + entry.timestamp + " | " + entry.message
            if entry.data != null {
                log_content = log_content + " | " + self.stringify_data(entry.data)
            }
            log_content = log_content + "\n"
        }

        try {
            write_file(filename, log_content)
            print("Debug log saved to: " + filename)
        } catch (error) {
            print("Failed to save debug log: " + error.message)
        }
    }

    func profile_function(function_to_profile, iterations) {
        let start_time = get_current_time_milliseconds()

        for i in range(0, iterations) {
            function_to_profile()
        }

        let end_time = get_current_time_milliseconds()
        let total_time = end_time - start_time
        let avg_time = total_time / iterations

        print("Performance Profile:")
        print("  Total time: " + total_time + "ms")
        print("  Iterations: " + iterations)
        print("  Average time per call: " + avg_time + "ms")

        return {
            "total_time": total_time,
            "iterations": iterations,
            "average_time": avg_time
        }
    }
}

// Example of debugging a problematic function
class DebuggableCalculator {
    func init() {
        self.debug = DebugHelper()
        self.operations_count = 0
    }

    func divide_with_debug(numerator, denominator) {
        self.debug.trace_function_call("divide", {
            "numerator": numerator,
            "denominator": denominator
        })

        // Check invariants
        self.debug.assert_invariant(
            typeof(numerator) == "number",
            "Numerator must be a number"
        )
        self.debug.assert_invariant(
            typeof(denominator) == "number",
            "Denominator must be a number"
        )

        self.debug.debug_log("Checking for division by zero", null)
        if denominator == 0 {
            self.debug.debug_log("Division by zero detected!", null)
            throw {"message": "Cannot divide by zero"}
        }

        let result = numerator / denominator
        self.debug.trace_variable_change("operations_count", self.operations_count, self.operations_count + 1)
        self.operations_count = self.operations_count + 1

        self.debug.trace_function_exit("divide", result)
        return result
    }

    func batch_divide(number_pairs) {
        self.debug.debug_log("Starting batch division", {"pairs_count": number_pairs.length})

        let results = []
        for i in range(0, number_pairs.length) {
            let pair = number_pairs[i]
            self.debug.debug_log("Processing pair " + i, pair)

            try {
                let result = self.divide_with_debug(pair.numerator, pair.denominator)
                results = results + [{"success": true, "result": result}]
            } catch (error) {
                self.debug.debug_log("Error in pair " + i, error.message)
                results = results + [{"success": false, "error": error.message}]
            }
        }

        self.debug.debug_log("Batch division complete", {"results_count": results.length})
        return results
    }
}

// Demonstrate debugging
let calculator = DebuggableCalculator()

let test_pairs = [
    {"numerator": 10, "denominator": 2},
    {"numerator": 15, "denominator": 0},  // This will cause an error
    {"numerator": 7, "denominator": 3}
]

let results = calculator.batch_divide(test_pairs)
calculator.debug.dump_debug_log("calculator_debug.log")

print("Division results:")
for i in range(0, results.length) {
    let result = results[i]
    if result.success {
        print("Pair " + i + ": " + result.result)
    } else {
        print("Pair " + i + ": ERROR - " + result.error)
    }
}
```

## Test-Driven Development (TDD)

_"TDD isn't just about testing - it's about design. When you write the test first, you're forced to think about how your code should be used before you write it."_

### The Red-Green-Refactor Cycle

```sona
// TDD Example: Building a String Utility Class

// Step 1: RED - Write a failing test
class StringUtilsTests {
    func init() {
        self.suite = TestSuite("StringUtils")
        self.assert = Assertions()
        self.setup_tests()
    }

    func setup_tests() {
        // First test - reverse string
        self.suite.add_test("Reverse simple string", func() {
            let utils = StringUtils()
            let result = utils.reverse("hello")
            self.assert.assert_equals(result, "olleh", "Should reverse string correctly")
        })

        // This test will fail until we implement StringUtils
        self.suite.add_test("Reverse empty string", func() {
            let utils = StringUtils()
            let result = utils.reverse("")
            self.assert.assert_equals(result, "", "Empty string should remain empty")
        })

        self.suite.add_test("Count words in sentence", func() {
            let utils = StringUtils()
            let result = utils.count_words("Hello world test")
            self.assert.assert_equals(result, 3, "Should count words correctly")
        })

        self.suite.add_test("Count words with extra spaces", func() {
            let utils = StringUtils()
            let result = utils.count_words("  Hello    world  ")
            self.assert.assert_equals(result, 2, "Should handle extra spaces")
        })

        self.suite.add_test("Capitalize first letter", func() {
            let utils = StringUtils()
            let result = utils.capitalize_first("hello world")
            self.assert.assert_equals(result, "Hello world", "Should capitalize first letter only")
        })
    }

    func run_tests() {
        return self.suite.run_all_tests()
    }
}

// Step 2: GREEN - Write minimal code to make tests pass
class StringUtils {
    func reverse(text) {
        if text.length == 0 {
            return ""
        }

        let reversed = ""
        for i in range(text.length - 1, -1, -1) {
            reversed = reversed + text[i]
        }
        return reversed
    }

    func count_words(text) {
        if text.trim().length == 0 {
            return 0
        }

        // Split by spaces and filter out empty strings
        let words = text.trim().split(" ")
        let word_count = 0

        for word in words {
            if word.trim().length > 0 {
                word_count = word_count + 1
            }
        }

        return word_count
    }

    func capitalize_first(text) {
        if text.length == 0 {
            return ""
        }

        let first_char = text[0].to_upper_case()
        let rest = text.substring(1)
        return first_char + rest
    }
}

// Step 3: REFACTOR - Improve the code while keeping tests green
class StringUtilsRefactored {
    func reverse(text) {
        return self.validate_string_input(text, func(str) {
            if str.length == 0 {
                return ""
            }

            let chars = str.to_char_array()
            let reversed_chars = []

            for i in range(chars.length - 1, -1, -1) {
                reversed_chars = reversed_chars + [chars[i]]
            }

            return reversed_chars.join("")
        })
    }

    func count_words(text) {
        return self.validate_string_input(text, func(str) {
            if str.trim().length == 0 {
                return 0
            }

            // Use regex-like pattern for better word splitting
            let normalized = str.trim().replace_multiple_spaces_with_single()
            return normalized.split(" ").length
        })
    }

    func capitalize_first(text) {
        return self.validate_string_input(text, func(str) {
            if str.length == 0 {
                return ""
            }

            return str[0].to_upper_case() + str.substring(1).to_lower_case()
        })
    }

    func validate_string_input(input, processor) {
        if typeof(input) != "string" {
            throw {"message": "Input must be a string"}
        }

        return processor(input)
    }
}

// Enhanced tests for refactored version
class StringUtilsRefactoredTests {
    func init() {
        self.suite = TestSuite("StringUtilsRefactored")
        self.assert = Assertions()
        self.setup_tests()
    }

    func setup_tests() {
        // All original tests plus new ones for error handling
        self.suite.add_test("Reverse with null input", func() {
            let utils = StringUtilsRefactored()
            self.assert.assert_throws(
                func() { utils.reverse(null) },
                "Input must be a string",
                "Should reject null input"
            )
        })

        self.suite.add_test("Count words with number input", func() {
            let utils = StringUtilsRefactored()
            self.assert.assert_throws(
                func() { utils.count_words(123) },
                "Input must be a string",
                "Should reject numeric input"
            )
        })

        // Add all the original tests here too...
    }

    func run_tests() {
        return self.suite.run_all_tests()
    }
}
```

## Testing the Expense Tracker

_Let's apply comprehensive testing to our expense tracker from Chapter 7:_

```sona
class ExpenseTrackerTests {
    func init() {
        self.suite = TestSuite("ExpenseTracker")
        self.assert = Assertions()
        self.test_tracker = null
        self.test_file = "test_expenses.json"

        self.setup_all_tests()
    }

    func setup_all_tests() {
        self.suite.set_setup(func() {
            // Create a fresh tracker for each test
            self.test_tracker = ExpenseTracker()
            self.test_tracker.data_file = self.test_file  // Use test file

            // Clean up any existing test file
            try {
                delete_file(self.test_file)
            } catch (error) {
                // File might not exist, that's OK
            }
        })

        self.suite.set_teardown(func() {
            // Clean up test file after each test
            try {
                delete_file(self.test_file)
            } catch (error) {
                // Ignore cleanup errors
            }
        })

        // Test categories
        self.suite.add_test("Valid categories accepted", func() {
            self.test_valid_categories()
        })

        self.suite.add_test("Invalid categories rejected", func() {
            self.test_invalid_categories()
        })

        // Test expense addition
        self.suite.add_test("Add valid expense", func() {
            self.test_add_valid_expense()
        })

        self.suite.add_test("Add expense with invalid category", func() {
            self.test_add_expense_invalid_category()
        })

        // Test budget functionality
        self.suite.add_test("Set valid budget", func() {
            self.test_set_valid_budget()
        })

        self.suite.add_test("Budget alerts triggered", func() {
            self.test_budget_alerts()
        })

        // Test data persistence
        self.suite.add_test("Data persists between sessions", func() {
            self.test_data_persistence()
        })

        // Test reporting
        self.suite.add_test("Monthly spending calculation", func() {
            self.test_monthly_spending()
        })

        self.suite.add_test("CSV export format", func() {
            self.test_csv_export()
        })
    }

    func test_valid_categories() {
        for category in self.test_tracker.categories {
            let result = self.test_tracker.is_valid_category(category)
            self.assert.assert_true(result, "Category '" + category + "' should be valid")
        }
    }

    func test_invalid_categories() {
        let invalid_categories = ["InvalidCategory", "random", "xyz"]

        for category in invalid_categories {
            let result = self.test_tracker.is_valid_category(category)
            self.assert.assert_false(result, "Category '" + category + "' should be invalid")
        }
    }

    func test_add_valid_expense() {
        let expense = self.test_tracker.add_expense(25.50, "Food", "Lunch", "2025-06-26")

        self.assert.assert_not_null(expense, "Should return expense object")
        self.assert.assert_equals(expense.amount, 25.50, "Amount should match")
        self.assert.assert_equals(expense.category, "Food", "Category should match")
        self.assert.assert_equals(expense.description, "Lunch", "Description should match")

        // Check that it was added to the expenses list
        self.assert.assert_array_length(self.test_tracker.expenses.expenses, 1, "Should have one expense")

        let saved_expense = self.test_tracker.expenses.expenses[0]
        self.assert.assert_equals(saved_expense.amount, 25.50, "Saved amount should match")
    }

    func test_add_expense_invalid_category() {
        let expense = self.test_tracker.add_expense(25.50, "InvalidCategory", "Test", "2025-06-26")

        self.assert.assert_null(expense, "Should return null for invalid category")
        self.assert.assert_array_length(self.test_tracker.expenses.expenses, 0, "Should not add invalid expense")
    }

    func test_set_valid_budget() {
        let result = self.test_tracker.set_budget("Food", 300)

        self.assert.assert_true(result, "Should successfully set budget")
        self.assert.assert_not_null(self.test_tracker.expenses.budgets["Food"], "Budget should be saved")

        let budget = self.test_tracker.expenses.budgets["Food"]
        self.assert.assert_equals(budget.monthly_amount, 300, "Budget amount should match")
    }

    func test_budget_alerts() {
        // Set a low budget to trigger alerts easily
        self.test_tracker.set_budget("Food", 50)

        // Add expenses that exceed the budget
        self.test_tracker.add_expense(30, "Food", "Groceries", "2025-06-01")
        self.test_tracker.add_expense(25, "Food", "Dinner", "2025-06-02")  // This should trigger alert

        // Calculate spending
        let spending = self.test_tracker.get_monthly_spending("Food", "2025-06")
        self.assert.assert_equals(spending, 55, "Total spending should be 55")

        // Verify budget was exceeded
        self.assert.assert_true(spending > 50, "Should have exceeded budget")
    }

    func test_data_persistence() {
        // Add some data
        self.test_tracker.add_expense(20, "Food", "Test expense", "2025-06-26")
        self.test_tracker.set_budget("Food", 200)

        // Create new tracker instance (simulating app restart)
        let new_tracker = ExpenseTracker()
        new_tracker.data_file = self.test_file
        new_tracker.expenses = new_tracker.load_expenses()

        // Verify data was loaded
        self.assert.assert_array_length(new_tracker.expenses.expenses, 1, "Should load saved expense")
        self.assert.assert_not_null(new_tracker.expenses.budgets["Food"], "Should load saved budget")

        let loaded_expense = new_tracker.expenses.expenses[0]
        self.assert.assert_equals(loaded_expense.amount, 20, "Loaded expense amount should match")
    }

    func test_monthly_spending() {
        // Add expenses from different months
        self.test_tracker.add_expense(30, "Food", "June expense 1", "2025-06-01")
        self.test_tracker.add_expense(25, "Food", "June expense 2", "2025-06-15")
        self.test_tracker.add_expense(40, "Food", "May expense", "2025-05-20")

        let june_spending = self.test_tracker.get_monthly_spending("Food", "2025-06")
        let may_spending = self.test_tracker.get_monthly_spending("Food", "2025-05")

        self.assert.assert_equals(june_spending, 55, "June spending should be 55")
        self.assert.assert_equals(may_spending, 40, "May spending should be 40")
    }

    func test_csv_export() {
        // Add some test data
        self.test_tracker.add_expense(25.50, "Food", "Test meal", "2025-06-01")
        self.test_tracker.add_expense(15.75, "Transportation", "Bus fare", "2025-06-02")

        let csv_file = "test_export.csv"
        let result = self.test_tracker.export_to_csv(csv_file, "2025-06")

        self.assert.assert_true(result, "CSV export should succeed")

        // Read and verify CSV content
        try {
            let content = read_file(csv_file)
            let lines = content.split("\n")

            self.assert.assert_true(lines.length >= 3, "Should have header + 2 data rows + possible empty line")

            // Check header
            self.assert.assert_true(lines[0].starts_with("Date,Category,Amount"), "Should have correct header")

            // Check first data row
            self.assert.assert_true(lines[1].contains("2025-06-01"), "Should contain first expense date")
            self.assert.assert_true(lines[1].contains("Food"), "Should contain first expense category")
            self.assert.assert_true(lines[1].contains("25.5"), "Should contain first expense amount")

            // Clean up
            delete_file(csv_file)
        } catch (error) {
            self.assert.assert_true(false, "Should be able to read exported CSV file")
        }
    }

    func run_tests() {
        return self.suite.run_all_tests()
    }
}

// Integration tests
class ExpenseTrackerIntegrationTests {
    func init() {
        self.suite = TestSuite("ExpenseTracker Integration")
        self.assert = Assertions()
        self.setup_integration_tests()
    }

    func setup_integration_tests() {
        self.suite.add_test("Complete workflow simulation", func() {
            self.test_complete_workflow()
        })

        self.suite.add_test("Data export and import cycle", func() {
            self.test_export_import_cycle()
        })

        self.suite.add_test("Large dataset performance", func() {
            self.test_large_dataset()
        })
    }

    func test_complete_workflow() {
        let tracker = ExpenseTracker()
        tracker.data_file = "integration_test.json"

        // Simulate a month of expenses
        let expenses_data = [
            {"amount": 45.20, "category": "Food", "description": "Groceries", "date": "2025-06-01"},
            {"amount": 12.50, "category": "Transportation", "description": "Bus pass", "date": "2025-06-02"},
            {"amount": 25.00, "category": "Entertainment", "description": "Movie", "date": "2025-06-03"},
            {"amount": 85.75, "category": "Food", "description": "Restaurant", "date": "2025-06-05"},
            {"amount": 15.00, "category": "Transportation", "description": "Taxi", "date": "2025-06-07"}
        ]

        // Set budgets
        tracker.set_budget("Food", 200)
        tracker.set_budget("Transportation", 50)
        tracker.set_budget("Entertainment", 100)

        // Add all expenses
        for expense_data in expenses_data {
            let expense = tracker.add_expense(
                expense_data.amount,
                expense_data.category,
                expense_data.description,
                expense_data.date
            )
            self.assert.assert_not_null(expense, "Each expense should be added successfully")
        }

        // Verify totals
        let food_total = tracker.get_monthly_spending("Food", "2025-06")
        let transport_total = tracker.get_monthly_spending("Transportation", "2025-06")
        let entertainment_total = tracker.get_monthly_spending("Entertainment", "2025-06")

        self.assert.assert_equals(food_total, 130.95, "Food total should be correct")
        self.assert.assert_equals(transport_total, 27.50, "Transportation total should be correct")
        self.assert.assert_equals(entertainment_total, 25.00, "Entertainment total should be correct")

        // Generate and verify report
        let report_file = "integration_report.txt"
        let report_result = tracker.generate_monthly_report("2025-06", report_file)
        self.assert.assert_true(report_result, "Report generation should succeed")

        // Verify report file exists and has content
        try {
            let report_content = read_file(report_file)
            self.assert.assert_true(report_content.length > 0, "Report should have content")
            self.assert.assert_true(report_content.contains("Monthly Expense Report"), "Report should have title")

            // Clean up
            delete_file("integration_test.json")
            delete_file(report_file)
        } catch (error) {
            self.assert.assert_true(false, "Should be able to read generated report")
        }
    }

    func test_export_import_cycle() {
        let original_tracker = ExpenseTracker()
        original_tracker.data_file = "original_test.json"

        // Add some data
        original_tracker.add_expense(50, "Food", "Test expense", "2025-06-01")
        original_tracker.set_budget("Food", 300)

        // Export data
        let export_file = "export_test.json"
        let export_result = original_tracker.export_data(export_file)
        self.assert.assert_true(export_result, "Export should succeed")

        // Create new tracker and import
        let new_tracker = ExpenseTracker()
        new_tracker.data_file = "imported_test.json"
        let import_result = new_tracker.import_data(export_file)
        self.assert.assert_true(import_result, "Import should succeed")

        // Verify imported data
        self.assert.assert_array_length(new_tracker.expenses.expenses, 1, "Should import expense")
        self.assert.assert_not_null(new_tracker.expenses.budgets["Food"], "Should import budget")

        let imported_expense = new_tracker.expenses.expenses[0]
        self.assert.assert_equals(imported_expense.amount, 50, "Imported expense amount should match")

        // Clean up
        try {
            delete_file("original_test.json")
            delete_file("imported_test.json")
            delete_file(export_file)
        } catch (error) {
            // Ignore cleanup errors
        }
    }

    func test_large_dataset() {
        let tracker = ExpenseTracker()
        tracker.data_file = "large_test.json"

        let start_time = get_current_time_milliseconds()

        // Add 1000 expenses
        for i in range(0, 1000) {
            let amount = 10 + (i % 100)  // Amounts from 10 to 109
            let category = tracker.categories[i % tracker.categories.length]
            let description = "Test expense " + i
            let date = "2025-06-" + ((i % 30) + 1).toString().pad_left(2, "0")

            let expense = tracker.add_expense(amount, category, description, date)
            if i % 100 == 0 {
                print("Added " + i + " expenses...")
            }
        }

        let add_time = get_current_time_milliseconds() - start_time
        print("Time to add 1000 expenses: " + add_time + "ms")

        // Test performance of calculations
        let calc_start = get_current_time_milliseconds()
        let summary = tracker.get_spending_summary("2025-06")
        let calc_time = get_current_time_milliseconds() - calc_start

        print("Time to calculate summary: " + calc_time + "ms")

        // Verify the data makes sense
        self.assert.assert_true(summary.total > 0, "Should have positive total")
        self.assert.assert_equals(tracker.expenses.expenses.length, 1000, "Should have 1000 expenses")

        // Performance assertions
        self.assert.assert_true(add_time < 5000, "Adding 1000 expenses should take less than 5 seconds")
        self.assert.assert_true(calc_time < 1000, "Summary calculation should take less than 1 second")

        // Clean up
        try {
            delete_file("large_test.json")
        } catch (error) {
            // Ignore cleanup errors
        }
    }

    func run_tests() {
        return self.suite.run_all_tests()
    }
}

// Run all tests
print("=== Running Comprehensive Expense Tracker Tests ===\n")

let unit_tests = ExpenseTrackerTests()
let unit_results = unit_tests.run_tests()

let integration_tests = ExpenseTrackerIntegrationTests()
let integration_results = integration_tests.run_tests()

if unit_results && integration_results {
    print("🎉 All tests passed! Expense Tracker is ready for production.")
} else {
    print("❌ Some tests failed. Please review and fix issues before deploying.")
}
```

## Common Debugging Patterns

### Pattern 1: State Inspection

```sona
class StatefulObject {
    func init() {
        self.state = "initial"
        self.debug_history = []
    }

    func change_state(new_state, reason) {
        let old_state = self.state
        self.state = new_state

        // Record state change for debugging
        self.debug_history = self.debug_history + [{
            "timestamp": get_current_timestamp(),
            "old_state": old_state,
            "new_state": new_state,
            "reason": reason
        }]

        print("STATE CHANGE: " + old_state + " -> " + new_state + " (" + reason + ")")
    }

    func dump_state_history() {
        print("State Change History:")
        for change in self.debug_history {
            print("  " + change.timestamp + ": " + change.old_state +
                  " -> " + change.new_state + " (" + change.reason + ")")
        }
    }
}
```

### Pattern 2: Boundary Testing

```sona
class BoundaryTester {
    func test_numeric_boundaries(function, min_val, max_val) {
        let test_values = [
            min_val - 1,     // Below minimum
            min_val,         // At minimum
            min_val + 1,     // Just above minimum
            max_val - 1,     // Just below maximum
            max_val,         // At maximum
            max_val + 1      // Above maximum
        ]

        for value in test_values {
            try {
                let result = function(value)
                print("Value " + value + " -> " + result)
            } catch (error) {
                print("Value " + value + " -> ERROR: " + error.message)
            }
        }
    }
}
```

## Chapter Summary

### Key Concepts Mastered

-   **Testing Framework Design**: Building comprehensive test suites
-   **Systematic Debugging**: Using the LOCATE method for problem-solving
-   **Test-Driven Development**: Writing tests first to drive design
-   **Professional Validation**: Input validation and error handling
-   **Performance Testing**: Profiling and optimization verification
-   **Integration Testing**: End-to-end workflow validation

### Skills Acquired

-   [ ] Write unit tests that provide confidence in code changes
-   [ ] Debug systematically using evidence-based approaches
-   [ ] Apply TDD practices for better code design
-   [ ] Create robust error handling and validation
-   [ ] Build debugging tools and utilities
-   [ ] Test real-world applications comprehensively

### Testing Strategies Learned

1. **Unit Testing**: Individual function and method validation
2. **Integration Testing**: Component interaction verification
3. **Boundary Testing**: Edge case and limit testing
4. **Performance Testing**: Speed and resource usage validation
5. **Error Testing**: Exception and failure scenario handling
6. **State Testing**: Object lifecycle and state transition validation

### Professional Context

Testing and debugging skills are essential for:

-   **Production Applications**: Ensuring reliability and quality
-   **Team Collaboration**: Confident code integration and changes
-   **Maintenance**: Long-term code health and bug prevention
-   **Performance**: Meeting speed and efficiency requirements
-   **User Experience**: Preventing crashes and data loss

### Next Steps

In Chapter 9, we'll apply all these testing principles to building real applications. You'll create complete, tested applications that demonstrate professional development practices from conception to deployment.

---

_Andre's Testing Wisdom: Good tests are like good documentation - they tell you not just what the code does, but what it's supposed to do. When you write tests that clearly express your intentions, you're not just preventing bugs; you're creating a specification that will guide your code's evolution for years to come._
