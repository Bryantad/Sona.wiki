# Chapter 5: Data Structures - Arrays and Dictionaries

_Andre's Note: Welcome to the intermediate section! If you've mastered the basics from the first four chapters, you're ready to tackle more complex data organization. Think of this as learning to organize your digital workspace - just like how you might organize files in folders, we'll organize data in structures that make sense._

## Learning Objectives

By the end of this chapter, you will:

-   [ ] Master arrays for managing lists of related data
-   [ ] Understand dictionaries for key-value relationships
-   [ ] Use Sona's unified property access system effectively
-   [ ] Build a complete contact management system
-   [ ] Apply performance optimization techniques for data structures
-   [ ] Recognize common data manipulation patterns

## Visual Chapter Map

```
Data Structures Journey
├── Arrays (Lists of Things)
│   ├── Creating and accessing
│   ├── Adding and removing items
│   └── Iterating and searching
├── Dictionaries (Key-Value Pairs)
│   ├── Object-like data organization
│   ├── Dynamic property access
│   └── Nested structures
├── Sona's Unified Access
│   ├── Dot notation
│   ├── Bracket notation
│   └── Method chaining
└── Real-World Application
    └── Contact Management System
```

## Why Data Structures Matter

_Andre's Perspective: When I was designing Sona, I wanted to make data organization as intuitive as possible. In real life, we naturally group related things together - your contacts in your phone, your music organized by artist, your files in folders. Programming should feel just as natural._

Imagine trying to manage information about all your friends using only individual variables:

```sona
// This gets unwieldy very quickly!
let friend1_name = "Alice"
let friend1_phone = "555-0101"
let friend1_email = "alice@email.com"

let friend2_name = "Bob"
let friend2_phone = "555-0102"
let friend2_email = "bob@email.com"

// What if you have 50 friends? 100?
```

Data structures solve this problem elegantly:

```sona
// Much better!
let friends = [
    {"name": "Alice", "phone": "555-0101", "email": "alice@email.com"},
    {"name": "Bob", "phone": "555-0102", "email": "bob@email.com"}
]
```

## Arrays: Managing Lists of Information

### Creating and Working with Arrays

Arrays are like digital lists - ordered collections of items. In Sona, arrays are flexible and powerful:

```sona
// Creating arrays
let numbers = [1, 2, 3, 4, 5]
let names = ["Alice", "Bob", "Charlie"]
let mixed = [1, "hello", true, 3.14]  // Arrays can hold different types

// Accessing items (0-based indexing)
print(names[0])  // Outputs: Alice
print(numbers[2])  // Outputs: 3

// Getting array length
print("I have " + names.length + " friends")
```

### Adding and Removing Items

```sona
let shopping_list = ["apples", "bread", "milk"]

// Adding items
shopping_list = shopping_list + ["eggs"]  // Add at end
print(shopping_list)  // ["apples", "bread", "milk", "eggs"]

// Removing items (we'll build helper functions)
func remove_item(array, item) {
    let new_array = []
    for element in array {
        if element != item {
            new_array = new_array + [element]
        }
    }
    return new_array
}

shopping_list = remove_item(shopping_list, "bread")
print(shopping_list)  // ["apples", "milk", "eggs"]
```

### Practical Example: Grade Tracker

```sona
// Student grade management
let grades = [85, 92, 78, 96, 88]

func calculate_average(grade_list) {
    let total = 0
    for grade in grade_list {
        total = total + grade
    }
    return total / grade_list.length
}

func find_highest_grade(grade_list) {
    let highest = grade_list[0]
    for grade in grade_list {
        if grade > highest {
            highest = grade
        }
    }
    return highest
}

func get_grade_summary(grade_list) {
    let average = calculate_average(grade_list)
    let highest = find_highest_grade(grade_list)

    return {
        "average": average,
        "highest": highest,
        "total_assignments": grade_list.length,
        "passing": average >= 70
    }
}

let summary = get_grade_summary(grades)
print("Grade Summary:")
print("Average: " + summary.average)
print("Highest: " + summary.highest)
print("Status: " + (summary.passing ? "Passing" : "Needs Improvement"))
```

## Dictionaries: Key-Value Relationships

### Understanding Dictionary Structure

_Andre's Analogy: Think of dictionaries like a phone book or address book. Instead of looking up information by position (like in an array), you look it up by a meaningful key - like a person's name._

```sona
// Creating dictionaries
let person = {
    "name": "Alice Johnson",
    "age": 28,
    "city": "Seattle",
    "occupation": "Software Developer"
}

// Accessing values
print(person["name"])  // Bracket notation
print(person.age)      // Dot notation (Sona's unified access)

// Adding new information
person["phone"] = "555-0123"
person.email = "alice@example.com"

print(person)
```

### Dynamic Property Access

One of Sona's powerful features is unified property access:

```sona
let student = {
    "name": "Charlie",
    "grades": [85, 90, 78, 92],
    "major": "Computer Science"
}

// These are equivalent in Sona:
print(student["name"])    // Bracket notation
print(student.name)       // Dot notation

// Dynamic access using variables
let field = "major"
print(student[field])     // Outputs: Computer Science

// Method chaining with nested data
let first_grade = student.grades[0]
print("First grade: " + first_grade)
```

### Nested Data Structures

Real-world data often has multiple levels of organization:

```sona
let company = {
    "name": "Tech Solutions Inc",
    "departments": {
        "engineering": {
            "manager": "Sarah Kim",
            "employees": [
                {"name": "John", "role": "Senior Developer", "years": 5},
                {"name": "Maria", "role": "UI Designer", "years": 3}
            ]
        },
        "marketing": {
            "manager": "David Chen",
            "employees": [
                {"name": "Lisa", "role": "Content Writer", "years": 2}
            ]
        }
    }
}

// Accessing nested data
print(company.name)
print(company.departments.engineering.manager)
print(company.departments.engineering.employees[0].name)

// Function to find employee by name
func find_employee(company_data, employee_name) {
    for dept_name in ["engineering", "marketing"] {
        let dept = company_data.departments[dept_name]
        for employee in dept.employees {
            if employee.name == employee_name {
                return {
                    "found": true,
                    "department": dept_name,
                    "manager": dept.manager,
                    "employee": employee
                }
            }
        }
    }
    return {"found": false}
}

let search_result = find_employee(company, "Maria")
if search_result.found {
    print("Found " + search_result.employee.name + " in " + search_result.department)
}
```

## Building a Contact Management System

Let's build a practical application that demonstrates all these concepts:

```sona
// Contact Management System - Progressive Implementation

// Level 1: Basic contact storage
class ContactManager {
    func init() {
        self.contacts = []
        self.next_id = 1
    }

    func add_contact(name, phone, email) {
        let contact = {
            "id": self.next_id,
            "name": name,
            "phone": phone,
            "email": email,
            "created_date": self.get_current_date(),
            "tags": []
        }

        self.contacts = self.contacts + [contact]
        self.next_id = self.next_id + 1

        print("Added contact: " + name)
        return contact
    }

    func get_current_date() {
        // Simplified date function
        return "2025-06-26"  // In real implementation, this would be dynamic
    }

    func find_contact_by_name(name) {
        for contact in self.contacts {
            if contact.name == name {
                return contact
            }
        }
        return null
    }

    func find_contacts_by_tag(tag) {
        let matching_contacts = []
        for contact in self.contacts {
            for contact_tag in contact.tags {
                if contact_tag == tag {
                    matching_contacts = matching_contacts + [contact]
                    break  // Don't add the same contact twice
                }
            }
        }
        return matching_contacts
    }

    func add_tag_to_contact(contact_name, tag) {
        let contact = self.find_contact_by_name(contact_name)
        if contact != null {
            contact.tags = contact.tags + [tag]
            print("Added tag '" + tag + "' to " + contact_name)
            return true
        } else {
            print("Contact not found: " + contact_name)
            return false
        }
    }

    func get_contact_summary() {
        let total = self.contacts.length
        let tags_count = {}

        // Count tags
        for contact in self.contacts {
            for tag in contact.tags {
                if tags_count[tag] == null {
                    tags_count[tag] = 1
                } else {
                    tags_count[tag] = tags_count[tag] + 1
                }
            }
        }

        return {
            "total_contacts": total,
            "tag_summary": tags_count
        }
    }

    func display_all_contacts() {
        print("\n=== Contact List ===")
        for contact in self.contacts {
            print("Name: " + contact.name)
            print("Phone: " + contact.phone)
            print("Email: " + contact.email)
            if contact.tags.length > 0 {
                print("Tags: " + self.join_array(contact.tags, ", "))
            }
            print("---")
        }
    }

    func join_array(array, separator) {
        if array.length == 0 {
            return ""
        }

        let result = array[0]
        for i in range(1, array.length) {
            result = result + separator + array[i]
        }
        return result
    }
}

// Usage example
let contacts = ContactManager()

// Add some contacts
contacts.add_contact("Alice Johnson", "555-0101", "alice@email.com")
contacts.add_contact("Bob Smith", "555-0102", "bob@email.com")
contacts.add_contact("Charlie Brown", "555-0103", "charlie@email.com")

// Add tags for organization
contacts.add_tag_to_contact("Alice Johnson", "work")
contacts.add_tag_to_contact("Alice Johnson", "friend")
contacts.add_tag_to_contact("Bob Smith", "family")
contacts.add_tag_to_contact("Charlie Brown", "work")

// Display information
contacts.display_all_contacts()

let summary = contacts.get_contact_summary()
print("\nSummary:")
print("Total contacts: " + summary.total_contacts)
print("Tag distribution: " + summary.tag_summary)

// Find contacts by tag
let work_contacts = contacts.find_contacts_by_tag("work")
print("\nWork contacts: " + work_contacts.length)
```

## Performance Considerations

_Andre's Optimization Philosophy: "Premature optimization is the root of all evil, but understanding performance characteristics helps you make better design decisions from the start."_

### Array Performance Patterns

```sona
// Efficient: Building arrays with known size
func create_number_sequence(count) {
    let numbers = []
    for i in range(0, count) {
        numbers = numbers + [i]  // This creates a new array each time
    }
    return numbers
}

// Better approach for large datasets:
func create_number_sequence_optimized(count) {
    // In a real implementation, you'd use more efficient methods
    // This is conceptual for understanding
    let numbers = []
    let batch = []

    for i in range(0, count) {
        batch = batch + [i]

        // Process in batches to reduce memory overhead
        if batch.length >= 100 {
            numbers = numbers + batch
            batch = []
        }
    }

    // Add remaining items
    if batch.length > 0 {
        numbers = numbers + batch
    }

    return numbers
}
```

### Dictionary Performance Tips

```sona
// Efficient key access patterns
let user_cache = {}

func get_user_data(user_id) {
    // Check cache first
    if user_cache[user_id] != null {
        return user_cache[user_id]
    }

    // Simulate expensive operation
    let user_data = {
        "id": user_id,
        "name": "User " + user_id,
        "last_accessed": self.get_current_date()
    }

    // Cache the result
    user_cache[user_id] = user_data
    return user_data
}

// Efficient iteration over dictionaries
func process_user_settings(settings) {
    // Instead of checking every possible key
    let important_keys = ["theme", "language", "notifications"]

    for key in important_keys {
        if settings[key] != null {
            print("Processing " + key + ": " + settings[key])
        }
    }
}
```

## Common Data Manipulation Patterns

### Filtering and Transformation

```sona
// Pattern 1: Filter data based on criteria
func filter_active_users(users) {
    let active_users = []
    for user in users {
        if user.status == "active" && user.last_login_days <= 30 {
            active_users = active_users + [user]
        }
    }
    return active_users
}

// Pattern 2: Transform data structure
func users_to_summary(users) {
    let summaries = []
    for user in users {
        let summary = {
            "name": user.first_name + " " + user.last_name,
            "contact": user.email,
            "status": user.status
        }
        summaries = summaries + [summary]
    }
    return summaries
}

// Pattern 3: Group data by criteria
func group_users_by_department(users) {
    let groups = {}

    for user in users {
        let dept = user.department
        if groups[dept] == null {
            groups[dept] = []
        }
        groups[dept] = groups[dept] + [user]
    }

    return groups
}

// Pattern 4: Aggregate data
func calculate_department_stats(users) {
    let dept_groups = group_users_by_department(users)
    let stats = {}

    // This would iterate over dictionary keys in a real implementation
    let departments = ["engineering", "marketing", "sales"]  // Simplified

    for dept in departments {
        if dept_groups[dept] != null {
            let dept_users = dept_groups[dept]
            stats[dept] = {
                "count": dept_users.length,
                "avg_experience": calculate_avg_experience(dept_users)
            }
        }
    }

    return stats
}

func calculate_avg_experience(users) {
    if users.length == 0 {
        return 0
    }

    let total_experience = 0
    for user in users {
        total_experience = total_experience + user.years_experience
    }

    return total_experience / users.length
}
```

## Hands-On Exercises

### Exercise 1: Personal Media Library

Create a system to manage your books, movies, and music with ratings and categories.

```sona
// Your challenge: Implement a MediaLibrary class
class MediaLibrary {
    func init() {
        // Initialize your data structures here
    }

    func add_book(title, author, genre, rating) {
        // Add a book to your library
    }

    func add_movie(title, director, genre, year, rating) {
        // Add a movie to your library
    }

    func find_by_genre(media_type, genre) {
        // Find all items of a specific genre
    }

    func get_top_rated(media_type, count) {
        // Get the highest-rated items
    }

    func get_library_stats() {
        // Return summary statistics
    }
}
```

### Exercise 2: Smart Home Data Manager

Design a data structure for managing smart home devices and their states.

### Exercise 3: Recipe Collection

Build a recipe manager that handles ingredients, instructions, and dietary restrictions.

## Common Mistakes and How to Avoid Them

### Mistake 1: Modifying Arrays While Iterating

```sona
// WRONG: This can cause issues
let numbers = [1, 2, 3, 4, 5]
for i in range(0, numbers.length) {
    if numbers[i] % 2 == 0 {
        // Don't modify the array you're iterating over
        numbers = remove_item(numbers, numbers[i])  // Problematic!
    }
}

// RIGHT: Create a new array
let numbers = [1, 2, 3, 4, 5]
let odd_numbers = []
for number in numbers {
    if number % 2 != 0 {
        odd_numbers = odd_numbers + [number]
    }
}
numbers = odd_numbers
```

### Mistake 2: Assuming Dictionary Keys Exist

```sona
// WRONG: This can cause errors
let user = {"name": "Alice"}
print(user.age + 5)  // Error if 'age' doesn't exist

// RIGHT: Check for existence first
if user.age != null {
    print(user.age + 5)
} else {
    print("Age not specified")
}

// Or provide a default
let age = user.age != null ? user.age : 0
print(age + 5)
```

### Mistake 3: Inefficient Nested Loops

```sona
// WRONG: O(n²) complexity for simple lookups
func find_user_posts(users, posts) {
    for user in users {
        for post in posts {
            if post.author_id == user.id {
                print(user.name + " wrote: " + post.title)
            }
        }
    }
}

// BETTER: Create lookup tables
func find_user_posts_optimized(users, posts) {
    // Create user lookup
    let user_lookup = {}
    for user in users {
        user_lookup[user.id] = user
    }

    // Now iterate posts once
    for post in posts {
        let author = user_lookup[post.author_id]
        if author != null {
            print(author.name + " wrote: " + post.title)
        }
    }
}
```

## Debugging Data Structure Issues

### Visual Debugging Techniques

```sona
// Helper function for debugging complex data structures
func debug_print_structure(data, indent_level) {
    let indent = ""
    for i in range(0, indent_level) {
        indent = indent + "  "
    }

    if typeof(data) == "array" {
        print(indent + "Array[" + data.length + "]:")
        for i in range(0, data.length) {
            print(indent + "  [" + i + "]:")
            debug_print_structure(data[i], indent_level + 2)
        }
    } else if typeof(data) == "dictionary" {
        print(indent + "Dictionary:")
        // In practice, you'd iterate over actual keys
        // This is simplified for demonstration
        print(indent + "  (keys and values would be printed here)")
    } else {
        print(indent + typeof(data) + ": " + data)
    }
}

// Usage
let complex_data = {
    "users": [
        {"name": "Alice", "scores": [85, 90, 78]},
        {"name": "Bob", "scores": [92, 88, 95]}
    ],
    "metadata": {"version": "1.0", "created": "2025-06-26"}
}

debug_print_structure(complex_data, 0)
```

## Chapter Summary

### Key Concepts Mastered

-   **Arrays**: Ordered collections for managing lists of related data
-   **Dictionaries**: Key-value structures for organized, meaningful data access
-   **Unified Access**: Sona's flexible property access with both dot and bracket notation
-   **Nested Structures**: Complex data organization for real-world applications
-   **Performance Patterns**: Efficient approaches to data manipulation
-   **Common Patterns**: Filtering, transformation, grouping, and aggregation

### Skills Acquired

-   [ ] Create and manipulate arrays effectively
-   [ ] Design and use dictionary structures
-   [ ] Implement nested data organizations
-   [ ] Apply performance optimization techniques
-   [ ] Debug complex data structure issues
-   [ ] Build practical data management applications

### Next Steps

In Chapter 6, we'll explore Object-Oriented Programming in Sona, learning how to model real-world entities and relationships in code. The data structure skills you've learned here will be essential as we create more sophisticated applications.

### Professional Context

Data structures are fundamental to all programming work. The patterns you've learned here - organizing, accessing, and manipulating data - form the backbone of:

-   Database applications
-   Web development
-   Mobile apps
-   Data analysis tools
-   System integration projects

Master these concepts, and you'll be ready to tackle any programming challenge that involves organizing and managing information.

---

_Andre's Encouragement: Data structures might seem abstract at first, but they're the foundation of all the cool applications you'll build. Every app on your phone, every website you visit, every game you play - they all rely on organizing data efficiently. You're building the skills that power the digital world!_
