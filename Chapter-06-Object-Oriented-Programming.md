# 🏗️ Chapter 6: Object-Oriented Programming - Modeling the Real World

## 🎯 Welcome to Object-Oriented Programming!

**Ages 12-18:** Think of OOP like creating character sheets for a video game. Each character has stats (properties) and abilities (methods). You can create different types of characters that share some traits but have their own unique features.

**Ages 19-55+:** Object-oriented programming is a powerful paradigm that mirrors how we naturally think about the world. It allows you to model real-world entities as code objects with properties and behaviors, making your programs more intuitive, maintainable, and scalable.

**For neurodivergent minds:** OOP provides clear, logical structure that mirrors real-world relationships. We'll use consistent patterns, concrete examples, and step-by-step explanations to make these concepts feel natural and predictable.

---

## 🧠 Accessibility Features in This Chapter

### 🎯 ADHD Support
- **Concrete analogies**: Real-world comparisons for abstract concepts
- **Incremental building**: Start simple, add complexity gradually
- **Visual organization**: Clear diagrams and structure mapping
- **Practical projects**: Hands-on examples to maintain engagement

### 🌟 Autism Support
- **Consistent patterns**: Predictable structure across all examples
- **Logical progression**: Clear rules and systematic explanations
- **Concrete examples**: Tangible, relatable scenarios
- **Detailed explanations**: No assumptions about prior knowledge

### 💡 Learning Disabilities Support
- **Multiple explanations**: Same concept explained different ways
- **Visual representations**: Diagrams, charts, and code visualization
- **Plain language**: Technical terms clearly defined
- **Repetition and practice**: Key concepts reinforced throughout

### 🔧 Executive Function Support
- **Clear structure**: Organized progression through concepts
- **Planning templates**: Step-by-step project organization
- **Memory aids**: Summaries and reference guides
- **Decision frameworks**: Clear guidelines for design choices

---

## 🎯 Learning Objectives

By the end of this chapter, you will:

-   ✅ Understand classes and objects as models of real-world entities
-   ✅ Create classes with properties and methods
-   ✅ Use inheritance to build related classes efficiently
-   ✅ Implement a library management system
-   ✅ Apply common object-oriented design patterns
-   ✅ Build a complete RPG character system as your capstone project

## 🗺️ Visual Chapter Map

```
Object-Oriented Programming Journey
├── 🏗️ Classes and Objects
│   ├── Defining classes (blueprints)
│   ├── Creating instances (actual objects)
│   └── Properties and methods (data and behavior)
├── 🔗 The `self` Keyword
│   ├── Instance reference (pointing to "this" object)
│   ├── Method access (calling object's functions)
│   └── Property manipulation (changing object's data)
├── 🌳 Inheritance
│   ├── Parent-child relationships (sharing traits)
│   ├── Method overriding (customizing behavior)
│   └── Code reuse patterns (avoiding duplication)
├── 🌍 Real-World Modeling
│   ├── Library management system
│   ├── Design patterns and best practices
│   └── Professional architecture principles
└── 🎮 Capstone Project
    └── RPG Character System
```

## 🤔 Andre's Philosophy: Modeling the Real World in Code

### 🏠 The Natural Way of Thinking

When you describe anything in the real world, you naturally think in terms of:

**Properties (What it has):**
- Your car is red
- Your phone has a battery level
- Your pet has a name and age

**Behaviors (What it can do):**
- Your car can start, stop, and play music
- Your phone can make calls and send messages
- Your pet can eat, sleep, and play

### 🎯 Object-Oriented Programming Does the Same Thing

```sona
think "Just like describing real objects!"

think "My car is a red Honda Civic with 4 doors"
think "Properties: color=red, make=Honda, model=Civic, doors=4"

think "My car can start, stop, and play music"
think "Behaviors: start(), stop(), play_music()"

think "In programming, we call these:"
think "Properties = attributes/data"
think "Behaviors = methods/functions"
```

### 🧠 Why This Approach Works So Well

**For visual learners:**
- You can literally see the objects and their relationships
- Diagrams naturally represent class hierarchies
- Code structure mirrors real-world organization

**For kinesthetic learners:**
- You can manipulate objects and see immediate results
- Building systems feels like assembling real components
- Interactive experimentation reveals how things work

**For analytical minds:**
- Logical structure with clear rules and patterns
- Systematic approach to problem decomposition
- Predictable behavior based on defined interfaces

**For neurodivergent minds:**
- **Reduces cognitive load**: Complex systems broken into understandable objects
- **Provides structure**: Clear organization and predictable patterns
- **Supports executive function**: Natural way to organize and plan code

## 🏗️ Classes and Objects: The Foundation

### 🎯 What Are Classes and Objects?

**Think of it this way:**
- **Class**: A blueprint or template (like a cookie cutter)
- **Object**: An actual instance made from that blueprint (like a cookie)

```sona
think "Class = Blueprint for a car"
think "Object = Your actual car made from that blueprint"

think "You can make many cars from the same blueprint"
think "Each car has its own specific color, model, etc."
```

### 🏗️ Creating Your First Class

Let's start with a simple example everyone can relate to:

```sona
think "Creating a Student class - like a template for student records"

class Student:
    think "This is the blueprint for all students"
    
    function __init__(name, age, grade):
        think "This special function runs when we create a new student"
        self.name = name
        self.age = age
        self.grade = grade
        self.courses = []
        self.gpa = 0.0
    
    function introduce():
        think "This method makes the student introduce themselves"
        show "Hi! I'm " + self.name
        show "I'm " + str(self.age) + " years old"
        show "I'm in grade " + str(self.grade)
    
    function add_course(course_name):
        think "This method adds a course to the student's schedule"
        self.courses.append(course_name)
        show self.name + " enrolled in " + course_name
    
    function calculate_gpa(grades):
        think "This method calculates the student's GPA"
        when len(grades) > 0:
            self.gpa = sum(grades) / len(grades)
        show self.name + "'s GPA is " + str(self.gpa)

think "Now let's create actual student objects from our blueprint"

think "Create first student"
alice = Student("Alice Johnson", 16, 11)

think "Create second student"
bob = Student("Bob Smith", 17, 12)

think "Each student is unique, even though they use the same blueprint"
alice.introduce()
bob.introduce()
```

### 🧠 Understanding `self` - The Magic Keyword

**What is `self`?**
- `self` refers to the specific object instance
- It's like saying "this particular student" or "this specific car"
- Every method in a class automatically gets `self` as the first parameter

```sona
think "Understanding self with a simple analogy"

class Phone:
    function __init__(brand, model):
        think "self refers to THIS specific phone being created"
        self.brand = brand
        self.model = model
        self.battery = 100
        self.is_on = False
    
    function power_on():
        think "self.is_on means THIS phone's power state"
        self.is_on = True
        show "This " + self.brand + " " + self.model + " is now on"
    
    function use_battery(amount):
        think "self.battery means THIS phone's battery level"
        self.battery -= amount
        show "Battery level: " + str(self.battery) + "%"

think "Create two different phones"
my_phone = Phone("Apple", "iPhone 14")
your_phone = Phone("Samsung", "Galaxy S23")

think "Each phone has its own battery and state"
my_phone.power_on()
my_phone.use_battery(10)

your_phone.power_on()
your_phone.use_battery(5)

think "They're completely independent objects!"
```

### 🔍 Properties vs Methods

**Properties (Data):**
- Store information about the object
- Like variables inside the object
- Examples: `self.name`, `self.age`, `self.battery`

**Methods (Behavior):**
- Functions that belong to the object
- Can access and modify the object's properties
- Examples: `introduce()`, `power_on()`, `calculate_gpa()`

```sona
think "Properties and methods working together"

class BankAccount:
    function __init__(account_number, owner_name):
        think "Properties - data about this account"
        self.account_number = account_number
        self.owner_name = owner_name
        self.balance = 0.0
        self.transaction_history = []
    
    function deposit(amount):
        think "Method - behavior this account can perform"
        self.balance += amount
        transaction = "Deposited $" + str(amount)
        self.transaction_history.append(transaction)
        show transaction + ". New balance: $" + str(self.balance)
    
    function withdraw(amount):
        think "Method with logic - checks before acting"
        when amount <= self.balance:
            self.balance -= amount
            transaction = "Withdrew $" + str(amount)
            self.transaction_history.append(transaction)
            show transaction + ". New balance: $" + str(self.balance)
        else:
            show "Insufficient funds! Balance: $" + str(self.balance)
    
    function get_statement():
        think "Method that returns information"
        show "Account Statement for " + self.owner_name
        show "Account Number: " + self.account_number
        show "Current Balance: $" + str(self.balance)
        show "Recent Transactions:"
        for transaction in self.transaction_history:
            show "  - " + transaction

think "Create and use a bank account"
account = BankAccount("12345", "Alice Johnson")

account.deposit(1000)
account.withdraw(250)
account.deposit(500)
account.withdraw(2000)  think "This should fail"
account.get_statement()
```

### 🎯 Class Design Best Practices

**For ADHD support:**
- **Keep classes focused**: Each class should have one main responsibility
- **Use clear naming**: Class names should immediately tell you what they represent
- **Limit complexity**: Don't put too many methods in one class

**For autism support:**
- **Consistent patterns**: Follow the same structure for all classes
- **Predictable behavior**: Methods should do what their names suggest
- **Clear interfaces**: Make it obvious how to use each class

**For everyone:**
- **Think real-world**: Model classes after things you can touch and see
- **Start simple**: Begin with basic properties and methods, then add complexity
- **Test frequently**: Create objects and try using them as you build

### 🧠 Memory Aids for Class Design

**The "Is-A" vs "Has-A" Test:**
- **Is-A**: Use inheritance (Dog is-a Animal)
- **Has-A**: Use composition (Car has-a Engine)

**The "Single Responsibility" Rule:**
- Each class should have one main job
- If you can't describe the class in one sentence, it's probably too complex

## 🌳 Inheritance: Building Relationships Between Classes

### 🎯 What Is Inheritance?

**Think of inheritance like family relationships:**
- Children inherit traits from their parents
- They get some things automatically (eye color, height)
- But they can also have their own unique traits
- They can even do things differently than their parents

```sona
think "Inheritance in programming works the same way"

think "Parent class = general, common traits"
think "Child class = specific, specialized traits"
think "Child inherits everything from parent, but can add or change things"
```

### 🏗️ Creating a Class Hierarchy

Let's build a vehicle system to demonstrate inheritance:

```sona
think "Base Vehicle class - common to all vehicles"

class Vehicle:
    function __init__(make, model, year):
        think "Properties all vehicles share"
        self.make = make
        self.model = model
        self.year = year
        self.is_running = False
        self.fuel_level = 100
    
    function start():
        think "Behavior all vehicles share"
        self.is_running = True
        show "The " + str(self.year) + " " + self.make + " " + self.model + " starts up!"
    
    function stop():
        self.is_running = False
        show "Vehicle stopped."
    
    function use_fuel(amount):
        self.fuel_level -= amount
        show "Fuel level: " + str(self.fuel_level) + "%"
    
    function get_info():
        return str(self.year) + " " + self.make + " " + self.model

think "Car class - inherits from Vehicle but adds car-specific features"

class Car(Vehicle):
    function __init__(make, model, year, doors, trunk_size):
        think "Call parent constructor to set up basic vehicle properties"
        super().__init__(make, model, year)
        
        think "Add car-specific properties"
        self.doors = doors
        self.trunk_size = trunk_size
        self.passengers = []
    
    function add_passenger(name):
        think "Car-specific behavior"
        when len(self.passengers) < 5:  think "Most cars hold 5 people"
            self.passengers.append(name)
            show name + " got in the car"
        else:
            show "Car is full!"
    
    function honk():
        think "Car-specific behavior"
        show "Beep beep!"
    
    function get_info():
        think "Override parent method with car-specific info"
        basic_info = super().get_info()
        return basic_info + " (" + str(self.doors) + " doors)"

think "Motorcycle class - also inherits from Vehicle"

class Motorcycle(Vehicle):
    function __init__(make, model, year, engine_size):
        super().__init__(make, model, year)
        self.engine_size = engine_size
        self.has_rider = False
    
    function mount():
        think "Motorcycle-specific behavior"
        self.has_rider = True
        show "Rider mounted the motorcycle"
    
    function rev_engine():
        think "Motorcycle-specific behavior"
        show "VROOOOM! The " + str(self.engine_size) + "cc engine roars!"
    
    function get_info():
        basic_info = super().get_info()
        return basic_info + " (" + str(self.engine_size) + "cc)"

think "Create instances and test inheritance"

my_car = Car("Toyota", "Camry", 2023, 4, "Large")
my_motorcycle = Motorcycle("Harley-Davidson", "Sportster", 2023, 883)

think "Both inherit basic vehicle methods"
my_car.start()
my_motorcycle.start()

think "Both use inherited fuel system"
my_car.use_fuel(10)
my_motorcycle.use_fuel(5)

think "Each has its own specific methods"
my_car.add_passenger("Alice")
my_car.honk()

my_motorcycle.mount()
my_motorcycle.rev_engine()

think "Each has customized info display"
show "Car info: " + my_car.get_info()
show "Motorcycle info: " + my_motorcycle.get_info()
```

### 🔄 Method Overriding

**Method overriding** lets child classes customize behavior they inherit from their parent:

```sona
think "Different animals make different sounds"

class Animal:
    function __init__(name):
        self.name = name
        self.energy = 100
    
    function make_sound():
        think "Generic animal sound"
        show self.name + " makes a sound"
    
    function eat():
        self.energy += 20
        show self.name + " eats and gains energy"
    
    function sleep():
        self.energy = 100
        show self.name + " sleeps and restores energy"

class Dog(Animal):
    function __init__(name, breed):
        super().__init__(name)
        self.breed = breed
    
    function make_sound():
        think "Override parent method with dog-specific sound"
        show self.name + " barks: Woof! Woof!"
    
    function fetch():
        think "Dog-specific behavior"
        show self.name + " fetches the ball!"

class Cat(Animal):
    function __init__(name, color):
        super().__init__(name)
        self.color = color
    
    function make_sound():
        think "Override parent method with cat-specific sound"
        show self.name + " meows: Meow! Meow!"
    
    function climb():
        think "Cat-specific behavior"
        show self.name + " climbs up high!"

class Bird(Animal):
    function __init__(name, species):
        super().__init__(name)
        self.species = species
    
    function make_sound():
        think "Override parent method with bird-specific sound"
        show self.name + " chirps: Tweet! Tweet!"
    
    function fly():
        think "Bird-specific behavior"
        show self.name + " flies through the air!"

think "Create a pet family"
pets = [
    Dog("Buddy", "Golden Retriever"),
    Cat("Whiskers", "Orange Tabby"),
    Bird("Tweety", "Canary")
]

think "Each pet makes its own sound"
for pet in pets:
    pet.make_sound()  think "Calls the overridden method"

think "Each pet has its own special abilities"
pets[0].fetch()  think "Dog can fetch"
pets[1].climb()  think "Cat can climb"
pets[2].fly()    think "Bird can fly"

think "But all pets share common behaviors"
for pet in pets:
    pet.eat()     think "All animals can eat"
    pet.sleep()   think "All animals can sleep"
```

### 🧠 Understanding Inheritance Relationships

**"Is-A" Relationships:**
- A Car **is-a** Vehicle
- A Dog **is-a** Animal
- A Student **is-a** Person

**Benefits of Inheritance:**
- **Code reuse**: Write common code once in the parent class
- **Consistency**: All child classes follow the same basic interface
- **Extensibility**: Easy to add new types without changing existing code
- **Polymorphism**: Can treat different types the same way

```sona
think "Practical example: Employee management system"

class Employee:
    function __init__(name, id_number, salary):
        self.name = name
        self.id_number = id_number
        self.salary = salary
        self.vacation_days = 20
    
    function get_info():
        return "Employee: " + self.name + " (ID: " + self.id_number + ")"
    
    function take_vacation(days):
        when days <= self.vacation_days:
            self.vacation_days -= days
            show self.name + " took " + str(days) + " vacation days"
        else:
            show "Not enough vacation days available"

class Developer(Employee):
    function __init__(name, id_number, salary, programming_language):
        super().__init__(name, id_number, salary)
        self.programming_language = programming_language
        self.projects = []
    
    function write_code():
        show self.name + " is writing " + self.programming_language + " code"
    
    function assign_project(project_name):
        self.projects.append(project_name)
        show self.name + " assigned to project: " + project_name

class Manager(Employee):
    function __init__(name, id_number, salary, team_size):
        super().__init__(name, id_number, salary)
        self.team_size = team_size
        self.team_members = []
    
    function hold_meeting():
        show self.name + " is holding a team meeting"
    
    function add_team_member(employee):
        self.team_members.append(employee)
        show employee.name + " added to " + self.name + "'s team"

think "Create different types of employees"
dev = Developer("Alice", "D001", 80000, "Python")
manager = Manager("Bob", "M001", 100000, 5)

think "All employees can use common methods"
dev.take_vacation(3)
manager.take_vacation(5)

think "Each type has specialized methods"
dev.write_code()
dev.assign_project("Website Redesign")

manager.hold_meeting()
manager.add_team_member(dev)
```

### 🎯 Inheritance Best Practices

**For ADHD support:**
- **Keep hierarchies shallow**: Don't create too many levels of inheritance
- **Use clear naming**: Parent and child relationships should be obvious
- **Focus on one concept**: Don't mix unrelated inheritance chains

**For autism support:**
- **Consistent patterns**: Follow the same inheritance structure throughout
- **Logical relationships**: Only use inheritance for true "is-a" relationships
- **Clear documentation**: Explain why inheritance is used in each case

**For everyone:**
- **Favor composition over inheritance**: Use inheritance for "is-a", composition for "has-a"
- **Don't inherit just for code reuse**: Inheritance should represent a logical relationship
- **Keep it simple**: Start with simple hierarchies and add complexity as needed

// Using our Car class
let my_car = Car("Honda", "Civic", "red", 4, 30)
print(my_car.get_info())

my_car.start()
my_car.play_music("Bohemian Rhapsody")
my_car.stop()
```

## Understanding Classes and Objects

### The Class Blueprint

Think of a class as a blueprint or template. Just like an architect's blueprint can be used to build many houses, a class can be used to create many objects.

```sona
// The blueprint (class)
class BankAccount {
    func init(owner_name, initial_balance) {
        self.owner = owner_name
        self.balance = initial_balance
        self.transaction_history = []
        self.account_number = self.generate_account_number()
    }

    func generate_account_number() {
## 🌍 Real-World Application: Library Management System

Let's build a comprehensive library management system that demonstrates all the OOP concepts we've learned:

```sona
think "Library Management System - Real-world OOP application"

class Book:
    function __init__(title, author, isbn, genre):
        self.title = title
        self.author = author
        self.isbn = isbn
        self.genre = genre
        self.is_available = True
        self.checkout_history = []
    
    function get_info():
        status = "Available" if self.is_available else "Checked Out"
        return self.title + " by " + self.author + " (" + status + ")"
    
    function checkout():
        when self.is_available:
            self.is_available = False
            return True
        else:
            return False
    
    function return_book():
        self.is_available = True

class Member:
    function __init__(name, member_id, membership_type):
        self.name = name
        self.member_id = member_id
        self.membership_type = membership_type
        self.checked_out_books = []
        self.fine_amount = 0.0
    
    function get_info():
        return self.name + " (ID: " + self.member_id + ", Type: " + self.membership_type + ")"
    
    function can_checkout():
        max_books = 5 if self.membership_type == "premium" else 3
        return len(self.checked_out_books) < max_books and self.fine_amount <= 0
    
    function add_fine(amount):
        self.fine_amount += amount
    
    function pay_fine():
        paid = self.fine_amount
        self.fine_amount = 0.0
        return paid

class Library:
    function __init__(name):
        self.name = name
        self.books = []
        self.members = []
        self.checkouts = {}  think "member_id -> list of books"
    
    function add_book(book):
        self.books.append(book)
        show "Added book: " + book.title
    
    function add_member(member):
        self.members.append(member)
        show "Added member: " + member.name
    
    function find_book(title):
        for book in self.books:
            when book.title.lower() == title.lower():
                return book
        return None
    
    function find_member(member_id):
        for member in self.members:
            when member.member_id == member_id:
                return member
        return None
    
    function checkout_book(member_id, book_title):
        member = self.find_member(member_id)
        book = self.find_book(book_title)
        
        when not member:
            show "Member not found"
            return False
        
        when not book:
            show "Book not found"
            return False
        
        when not member.can_checkout():
            show "Member cannot checkout books (fines or limit reached)"
            return False
        
        when book.checkout():
            member.checked_out_books.append(book)
            show member.name + " checked out: " + book.title
            return True
        else:
            show "Book is not available"
            return False
    
    function return_book(member_id, book_title):
        member = self.find_member(member_id)
        book = self.find_book(book_title)
        
        when not member or not book:
            show "Member or book not found"
            return False
        
        when book in member.checked_out_books:
            book.return_book()
            member.checked_out_books.remove(book)
            show member.name + " returned: " + book.title
            return True
        else:
            show "Book was not checked out by this member"
            return False
    
    function search_books(query):
        results = []
        query_lower = query.lower()
        
        for book in self.books:
            when (query_lower in book.title.lower() or
                  query_lower in book.author.lower() or
                  query_lower in book.genre.lower()):
                results.append(book)
        
        return results
    
    function get_member_status(member_id):
        member = self.find_member(member_id)
        when not member:
            show "Member not found"
            return
        
        show "=== Member Status ==="
        show member.get_info()
        show "Fine Amount: $" + str(member.fine_amount)
        show "Checked Out Books:"
        for book in member.checked_out_books:
            show "  - " + book.title
        show "===================="
    
    function generate_report():
        show "=== Library Report ==="
        show "Library: " + self.name
        show "Total Books: " + str(len(self.books))
        show "Total Members: " + str(len(self.members))
        
        available_books = [book for book in self.books if book.is_available]
        show "Available Books: " + str(len(available_books))
        
        show "=================="

think "Let's test our library system!"

think "Create a library"
library = Library("Sona Community Library")

think "Add some books"
library.add_book(Book("The Great Gatsby", "F. Scott Fitzgerald", "978-0-7432-7356-5", "Fiction"))
library.add_book(Book("To Kill a Mockingbird", "Harper Lee", "978-0-06-112008-4", "Fiction"))
library.add_book(Book("1984", "George Orwell", "978-0-452-28423-4", "Dystopian"))
library.add_book(Book("Pride and Prejudice", "Jane Austen", "978-0-14-143951-8", "Romance"))

think "Add some members"
library.add_member(Member("Alice Johnson", "M001", "premium"))
library.add_member(Member("Bob Smith", "M002", "standard"))
library.add_member(Member("Charlie Brown", "M003", "standard"))

think "Test checkout system"
library.checkout_book("M001", "The Great Gatsby")
library.checkout_book("M002", "1984")
library.checkout_book("M003", "Pride and Prejudice")

think "Try to checkout unavailable book"
library.checkout_book("M003", "The Great Gatsby")

think "Check member status"
library.get_member_status("M001")
library.get_member_status("M002")

think "Search for books"
search_results = library.search_books("fiction")
show "Search results for 'fiction':"
for book in search_results:
    show "  - " + book.get_info()

think "Return a book"
library.return_book("M001", "The Great Gatsby")

think "Now Charlie can check it out"
library.checkout_book("M003", "The Great Gatsby")

think "Generate library report"
library.generate_report()
```

### 🎯 Advanced OOP Concepts

Now let's extend our library system with some advanced concepts:

```sona
think "Advanced library system with specialized book types"

class DigitalBook(Book):
    function __init__(title, author, isbn, genre, file_size, format):
        super().__init__(title, author, isbn, genre)
        self.file_size = file_size
        self.format = format
        self.download_count = 0
    
    function download():
        self.download_count += 1
        show "Downloaded: " + self.title + " (" + self.format + ")"
    
    function get_info():
        basic_info = super().get_info()
        return basic_info + " [Digital: " + self.format + "]"

class AudioBook(Book):
    function __init__(title, author, isbn, genre, duration, narrator):
        super().__init__(title, author, isbn, genre)
        self.duration = duration
        self.narrator = narrator
        self.playback_position = 0
    
    function play():
        show "Playing: " + self.title + " narrated by " + self.narrator
    
    function get_info():
        basic_info = super().get_info()
        return basic_info + " [Audio: " + str(self.duration) + " min]"

class LibraryCard:
    function __init__(member):
        self.member = member
        self.issue_date = "2025-07-14"  think "In real app, use current date"
        self.expiry_date = "2026-07-14"
        self.is_active = True
    
    function renew():
        self.expiry_date = "2027-07-14"  think "Extend by one year"
        show "Card renewed for " + self.member.name
    
    function deactivate():
        self.is_active = False
        show "Card deactivated for " + self.member.name

class AdvancedLibrary(Library):
    function __init__(name):
        super().__init__(name)
        self.library_cards = {}
        self.reservation_system = {}
    
    function issue_card(member):
        card = LibraryCard(member)
        self.library_cards[member.member_id] = card
        show "Issued library card to " + member.name
    
    function reserve_book(member_id, book_title):
        member = self.find_member(member_id)
        book = self.find_book(book_title)
        
        when not member or not book:
            show "Member or book not found"
            return False
        
        when book.is_available:
            show "Book is available for checkout, no reservation needed"
            return False
        
        when book_title not in self.reservation_system:
            self.reservation_system[book_title] = []
        
        self.reservation_system[book_title].append(member)
        show member.name + " reserved: " + book_title
        return True
    
    function process_return_with_reservations(member_id, book_title):
        when self.return_book(member_id, book_title):
            think "Check if anyone has reserved this book"
            when book_title in self.reservation_system:
                reservations = self.reservation_system[book_title]
                when len(reservations) > 0:
                    next_member = reservations.pop(0)
                    show "Book available for " + next_member.name + " (reservation)"
                    return True
        return False

think "Test advanced library features"
advanced_library = AdvancedLibrary("Advanced Community Library")

think "Add different types of books"
advanced_library.add_book(DigitalBook("Digital Future", "Tech Author", "978-1-234-56789-0", "Technology", "5MB", "PDF"))
advanced_library.add_book(AudioBook("History Tales", "Story Teller", "978-1-234-56789-1", "History", 240, "Famous Narrator"))

think "Test the advanced features"
alice = Member("Alice Johnson", "M001", "premium")
advanced_library.add_member(alice)
advanced_library.issue_card(alice)

think "Test reservation system"
advanced_library.checkout_book("M001", "Digital Future")
bob = Member("Bob Smith", "M002", "standard")
advanced_library.add_member(bob)
advanced_library.reserve_book("M002", "Digital Future")

think "Test return with reservations"
advanced_library.process_return_with_reservations("M001", "Digital Future")
```

### 🧠 OOP Design Patterns

**Common patterns that make code more maintainable:**

```sona
think "Factory Pattern - creating objects without specifying exact class"

class BookFactory:
    function create_book(book_type, title, author, isbn, genre, **kwargs):
        when book_type == "digital":
            return DigitalBook(title, author, isbn, genre, 
                             kwargs.get("file_size", "1MB"), 
                             kwargs.get("format", "PDF"))
        when book_type == "audio":
            return AudioBook(title, author, isbn, genre,
                           kwargs.get("duration", 120),
                           kwargs.get("narrator", "Unknown"))
        else:
            return Book(title, author, isbn, genre)

think "Observer Pattern - objects notify others about changes"

class NotificationService:
    function __init__():
        self.subscribers = []
    
    function subscribe(observer):
        self.subscribers.append(observer)
    
    function notify(message):
        for subscriber in self.subscribers:
            subscriber.update(message)

class EmailNotifier:
    function update(message):
        show "Email sent: " + message

class SMSNotifier:
    function update(message):
        show "SMS sent: " + message

think "Test design patterns"
factory = BookFactory()
digital_book = factory.create_book("digital", "Code Mastery", "Expert Coder", "123", "Tech", file_size="10MB")

notification_service = NotificationService()
notification_service.subscribe(EmailNotifier())
notification_service.subscribe(SMSNotifier())
notification_service.notify("New book added: " + digital_book.title)
```

## 🏆 Capstone Project: Complete Game Character System

Let's create a comprehensive game character system that showcases all OOP concepts:

```sona
think "Complete RPG Character System - Ultimate OOP Demo"

class Character:
    function __init__(name, character_class, level):
        self.name = name
        self.character_class = character_class
        self.level = level
        self.health = 100
        self.max_health = 100
        self.experience = 0
        self.gold = 0
        self.inventory = []
        self.equipment = {
            "weapon": None,
            "armor": None,
            "accessory": None
        }
        self.abilities = []
        self.stats = {
            "strength": 10,
            "defense": 10,
            "agility": 10,
            "intelligence": 10
        }
    
    function take_damage(damage):
        actual_damage = max(1, damage - self.stats["defense"])
        self.health = max(0, self.health - actual_damage)
        show self.name + " takes " + str(actual_damage) + " damage! HP: " + str(self.health)
        
        when self.health <= 0:
            show self.name + " has been defeated!"
            return True
        return False
    
    function heal(amount):
        old_health = self.health
        self.health = min(self.max_health, self.health + amount)
        healed = self.health - old_health
        show self.name + " heals for " + str(healed) + " HP! HP: " + str(self.health)
    
    function gain_experience(exp):
        self.experience += exp
        show self.name + " gains " + str(exp) + " experience!"
        
        while self.experience >= self.level * 100:
            self.level_up()
    
    function level_up():
        self.experience -= self.level * 100
        self.level += 1
        stat_increase = 2
        
        self.stats["strength"] += stat_increase
        self.stats["defense"] += stat_increase
        self.stats["agility"] += stat_increase
        self.stats["intelligence"] += stat_increase
        
        old_max_health = self.max_health
        self.max_health += 20
        self.health = self.max_health  think "Full heal on level up"
        
        show "🎉 " + self.name + " reached level " + str(self.level) + "!"
        show "Max HP increased by 20! All stats increased by " + str(stat_increase) + "!"
    
    function equip_item(item):
        when item.item_type in self.equipment:
            old_item = self.equipment[item.item_type]
            when old_item:
                self.unequip_item(old_item)
            
            self.equipment[item.item_type] = item
            self.apply_item_effects(item, True)
            show self.name + " equipped " + item.name
        else:
            show "Cannot equip " + item.name
    
    function unequip_item(item):
        for slot, equipped_item in self.equipment.items():
            when equipped_item == item:
                self.equipment[slot] = None
                self.apply_item_effects(item, False)
                show self.name + " unequipped " + item.name
                break
    
    function apply_item_effects(item, equipping):
        multiplier = 1 if equipping else -1
        for stat, bonus in item.stat_bonuses.items():
            self.stats[stat] += bonus * multiplier
    
    function add_to_inventory(item):
        self.inventory.append(item)
        show self.name + " picked up " + item.name
    
    function use_ability(ability_name, target):
        for ability in self.abilities:
            when ability.name == ability_name:
                return ability.use(self, target)
        show "Ability not found: " + ability_name
        return False
    
    function get_status():
        show "=== " + self.name + " Status ==="
        show "Class: " + self.character_class
        show "Level: " + str(self.level)
        show "HP: " + str(self.health) + "/" + str(self.max_health)
        show "Experience: " + str(self.experience)
        show "Gold: " + str(self.gold)
        show "Stats:"
        for stat, value in self.stats.items():
            show "  " + stat.capitalize() + ": " + str(value)
        show "Equipment:"
        for slot, item in self.equipment.items():
            item_name = item.name if item else "None"
            show "  " + slot.capitalize() + ": " + item_name
        show "========================"

class Warrior(Character):
    function __init__(name, level):
        super().__init__(name, "Warrior", level)
        self.stats["strength"] += 5
        self.stats["defense"] += 3
        self.abilities = [
            Ability("Slash", 15, "physical"),
            Ability("Shield Block", 0, "defense")
        ]
    
    function battle_cry():
        show self.name + " lets out a mighty battle cry!"
        self.stats["strength"] += 5
        show "Strength temporarily increased!"

class Mage(Character):
    function __init__(name, level):
        super().__init__(name, "Mage", level)
        self.stats["intelligence"] += 5
        self.stats["agility"] += 2
        self.max_mana = 50
        self.mana = 50
        self.abilities = [
            Ability("Fireball", 20, "magical"),
            Ability("Heal", 0, "healing")
        ]
    
    function cast_spell(spell_name, target):
        when self.mana >= 10:
            self.mana -= 10
            show self.name + " casts " + spell_name + "!"
            return self.use_ability(spell_name, target)
        else:
            show self.name + " doesn't have enough mana!"
            return False
    
    function meditate():
        self.mana = min(self.max_mana, self.mana + 15)
        show self.name + " meditates and recovers mana. Mana: " + str(self.mana)

class Rogue(Character):
    function __init__(name, level):
        super().__init__(name, "Rogue", level)
        self.stats["agility"] += 5
        self.stats["intelligence"] += 2
        self.stealth = False
        self.abilities = [
            Ability("Backstab", 25, "physical"),
            Ability("Poison Dart", 12, "poison")
        ]
    
    function sneak():
        self.stealth = True
        show self.name + " becomes stealthy!"
    
    function sneak_attack(target):
        when self.stealth:
            damage = 30
            self.stealth = False
            show self.name + " performs a sneak attack!"
            return target.take_damage(damage)
        else:
            show self.name + " is not stealthy!"
            return False

class Item:
    function __init__(name, item_type, value, stat_bonuses):
        self.name = name
        self.item_type = item_type
        self.value = value
        self.stat_bonuses = stat_bonuses
    
    function get_description():
        bonuses = []
        for stat, bonus in self.stat_bonuses.items():
            bonuses.append(stat.capitalize() + " +" + str(bonus))
        bonus_text = ", ".join(bonuses) if bonuses else "No stat bonuses"
        return self.name + " (" + self.item_type + ") - " + bonus_text

class Ability:
    function __init__(name, damage, ability_type):
        self.name = name
        self.damage = damage
        self.ability_type = ability_type
    
    function use(user, target):
        when self.ability_type == "physical":
            total_damage = self.damage + user.stats["strength"]
            show user.name + " uses " + self.name + "!"
            return target.take_damage(total_damage)
        when self.ability_type == "magical":
            total_damage = self.damage + user.stats["intelligence"]
            show user.name + " casts " + self.name + "!"
            return target.take_damage(total_damage)
        when self.ability_type == "healing":
            heal_amount = 25 + user.stats["intelligence"]
            show user.name + " uses " + self.name + "!"
            target.heal(heal_amount)
            return True
        when self.ability_type == "defense":
            show user.name + " uses " + self.name + "!"
            user.stats["defense"] += 5
            show "Defense increased temporarily!"
            return True
        else:
            show user.name + " uses " + self.name + "!"
            return target.take_damage(self.damage)

class GameWorld:
    function __init__():
        self.characters = []
        self.items = []
        self.locations = []
        self.active_battles = []
    
    function create_character(name, character_class, level):
        when character_class.lower() == "warrior":
            character = Warrior(name, level)
        when character_class.lower() == "mage":
            character = Mage(name, level)
        when character_class.lower() == "rogue":
            character = Rogue(name, level)
        else:
            character = Character(name, character_class, level)
        
        self.characters.append(character)
        show "Created " + character_class + " " + name + " at level " + str(level)
        return character
    
    function create_item(name, item_type, value, stat_bonuses):
        item = Item(name, item_type, value, stat_bonuses)
        self.items.append(item)
        return item
    
    function start_battle(character1, character2):
        battle = Battle(character1, character2)
        self.active_battles.append(battle)
        show "Battle started between " + character1.name + " and " + character2.name
        return battle
    
    function simulate_adventure():
        show "🗺️ Welcome to the Sona RPG Adventure!"
        
        think "Create heroes"
        hero = self.create_character("Hero", "Warrior", 1)
        mage_ally = self.create_character("Wizard", "Mage", 1)
        
        think "Create items"
        sword = self.create_item("Iron Sword", "weapon", 100, {"strength": 5})
        armor = self.create_item("Leather Armor", "armor", 80, {"defense": 3})
        magic_ring = self.create_item("Ring of Intelligence", "accessory", 150, {"intelligence": 4})
        
        think "Equip items"
        hero.equip_item(sword)
        hero.equip_item(armor)
        mage_ally.equip_item(magic_ring)
        
        think "Create enemies"
        goblin = self.create_character("Goblin", "Monster", 1)
        orc = self.create_character("Orc", "Monster", 2)
        
        think "Battle sequence"
        show "\n🔥 First Battle: Hero vs Goblin"
        battle1 = self.start_battle(hero, goblin)
        battle1.fight()
        
        show "\n🔥 Second Battle: Wizard vs Orc"
        battle2 = self.start_battle(mage_ally, orc)
        battle2.fight()
        
        think "Show final status"
        show "\n📊 Final Status:"
        hero.get_status()
        mage_ally.get_status()

class Battle:
    function __init__(character1, character2):
        self.character1 = character1
        self.character2 = character2
        self.turn = 1
    
    function fight():
        show "⚔️ Battle begins!"
        
        while self.character1.health > 0 and self.character2.health > 0:
            show "\n--- Turn " + str(self.turn) + " ---"
            
            think "Character 1 attacks"
            when self.character1.abilities:
                ability = self.character1.abilities[0]
                defeated = self.character1.use_ability(ability.name, self.character2)
                when defeated:
                    break
            
            think "Character 2 attacks (if still alive)"
            when self.character2.health > 0:
                when self.character2.abilities:
                    ability = self.character2.abilities[0]
                    defeated = self.character2.use_ability(ability.name, self.character1)
                    when defeated:
                        break
            
            self.turn += 1
            
            think "Prevent infinite battles"
            when self.turn > 10:
                show "Battle ended in a draw!"
                break
        
        think "Determine winner"
        when self.character1.health > 0 and self.character2.health <= 0:
            show "🏆 " + self.character1.name + " wins!"
            self.character1.gain_experience(50)
            self.character1.gold += 25
        when self.character2.health > 0 and self.character1.health <= 0:
            show "🏆 " + self.character2.name + " wins!"
            self.character2.gain_experience(50)
            self.character2.gold += 25

think "🎮 Let's run the complete RPG simulation!"
game_world = GameWorld()
game_world.simulate_adventure()
```

## 🎯 Key OOP Takeaways

### ✨ What You've Mastered:

1. **Classes & Objects**: Blueprint vs. actual things
2. **Inheritance**: Building on existing code
3. **Encapsulation**: Keeping data safe and organized
4. **Polymorphism**: Same interface, different behaviors
5. **Design Patterns**: Proven solutions to common problems
6. **Real-world Modeling**: Turning concepts into code

### 🧠 Neurodivergent-Friendly Learning Summary:

- **Visual Learners**: Use diagrams to map class relationships
- **Kinesthetic Learners**: Build physical models of object interactions
- **Auditory Learners**: Explain concepts out loud or record yourself
- **ADHD Support**: Break complex systems into smaller, manageable pieces
- **Autism Support**: Follow consistent patterns and clear structure
- **Executive Function**: Use checklists and step-by-step approaches

### 🚀 Next Steps:

1. **Practice**: Create your own class hierarchies
2. **Experiment**: Try different design patterns
3. **Build**: Make a complete application using OOP
4. **Share**: Show your creations to others
5. **Learn**: Explore advanced OOP concepts

### 💡 Pro Tips:

- **Start Simple**: Begin with basic classes before adding complexity
- **Use Inheritance Wisely**: Only when there's a true "is-a" relationship
- **Favor Composition**: Sometimes "has-a" is better than "is-a"
- **Keep it DRY**: Don't Repeat Yourself - reuse code through inheritance
- **Think in Objects**: Model real-world entities as classes

Remember: OOP is about organizing code in a way that mirrors how we think about the real world. Every complex system can be broken down into simpler, interacting parts!
```

// Each object has its own independent state
alice_account.deposit(200)
alice_account.withdraw(50)

bob_account.deposit(100)
bob_account.withdraw(25)

// Show individual statements
alice_account.get_statement()
bob_account.get_statement()
```

### The Power of `self`

_Andre's Explanation: The `self` keyword is like pointing to yourself when you're talking. When a method says `self.balance`, it means "MY balance" - the balance belonging to this specific object._

```sona
class Student {
    func init(name, grade_level) {
        self.name = name
        self.grade_level = grade_level
        self.grades = []
        self.gpa = 0.0
    }

    func add_grade(subject, grade) {
        let grade_entry = {"subject": subject, "grade": grade}
        self.grades = self.grades + [grade_entry]
        self.update_gpa()  // self calls its own method

        print(self.name + " received " + grade + " in " + subject)
    }

    func update_gpa() {
        if self.grades.length == 0 {
            self.gpa = 0.0
            return
        }

        let total_points = 0
        for grade_entry in self.grades {
            total_points = total_points + self.grade_to_points(grade_entry.grade)
        }

        self.gpa = total_points / self.grades.length
    }

    func grade_to_points(letter_grade) {
        if letter_grade == "A" {
            return 4.0
        } else if letter_grade == "B" {
            return 3.0
        } else if letter_grade == "C" {
            return 2.0
        } else if letter_grade == "D" {
            return 1.0
        } else {
            return 0.0
        }
    }

    func get_report_card() {
        print("\n=== Report Card for " + self.name + " ===")
        print("Grade Level: " + self.grade_level)
        print("GPA: " + self.gpa)
        print("\nGrades:")

        for grade_entry in self.grades {
            print("  " + grade_entry.subject + ": " + grade_entry.grade)
        }
        print("=====================================\n")
    }

    func is_honor_roll() {
        return self.gpa >= 3.5
    }
}

// Usage
let student = Student("Charlie Brown", "10th")
student.add_grade("Math", "A")
student.add_grade("English", "B")
student.add_grade("Science", "A")
student.add_grade("History", "B")

student.get_report_card()

if student.is_honor_roll() {
    print(student.name + " made honor roll!")
} else {
    print(student.name + " needs to study harder for honor roll.")
}
```

## Inheritance: Building Related Classes

_Andre's Design Philosophy: Inheritance is about recognizing relationships. A dog IS AN animal. A truck IS A vehicle. When you see these "is-a" relationships, inheritance can help you organize your code efficiently._

### Basic Inheritance

```sona
// Parent class (also called "base class" or "superclass")
class Animal {
    func init(name, species) {
        self.name = name
        self.species = species
        self.is_alive = true
        self.energy = 100
    }

    func eat(food) {
        self.energy = self.energy + 10
        if self.energy > 100 {
            self.energy = 100
        }
        print(self.name + " the " + self.species + " eats " + food)
    }

    func sleep() {
        self.energy = 100
        print(self.name + " is sleeping peacefully...")
    }

    func make_sound() {
        print(self.name + " makes a generic animal sound.")
    }

    func get_status() {
        return self.name + " (" + self.species + ") - Energy: " + self.energy + "/100"
    }
}

// Child class (also called "derived class" or "subclass")
class Dog extends Animal {
    func init(name, breed) {
        super.init(name, "Dog")  // Call parent constructor
        self.breed = breed
        self.tricks = []
        self.loyalty = 100
    }

    // Override parent method
    func make_sound() {
        print(self.name + " barks: Woof! Woof!")
    }

    // Add new methods specific to dogs
    func learn_trick(trick_name) {
        self.tricks = self.tricks + [trick_name]
        print(self.name + " learned to " + trick_name + "!")
    }

    func perform_trick(trick_name) {
        let can_perform = false
        for trick in self.tricks {
            if trick == trick_name {
                can_perform = true
                break
            }
        }

        if can_perform {
            self.energy = self.energy - 5
            print(self.name + " performs " + trick_name + "! Good dog!")
        } else {
            print(self.name + " doesn't know how to " + trick_name)
        }
    }

    func fetch() {
        if self.energy >= 20 {
            self.energy = self.energy - 20
            print(self.name + " happily fetches the ball!")
        } else {
            print(self.name + " is too tired to fetch.")
        }
    }

    // Override get_status to include dog-specific info
    func get_status() {
        let base_status = super.get_status()  // Call parent method
        return base_status + " | Breed: " + self.breed + " | Tricks: " + self.tricks.length
    }
}

class Cat extends Animal {
    func init(name, breed) {
        super.init(name, "Cat")
        self.breed = breed
        self.independence = 80
        self.favorite_spot = "windowsill"
    }

    func make_sound() {
        print(self.name + " purrs: Meow~")
    }

    func climb() {
        if self.energy >= 15 {
            self.energy = self.energy - 15
            print(self.name + " gracefully climbs to a high perch")
        } else {
            print(self.name + " is too tired to climb")
        }
    }

    func knock_over_object(object) {
        print(self.name + " deliberately knocks over the " + object)
        print("(Because that's what cats do)")
    }

    func get_status() {
        let base_status = super.get_status()
        return base_status + " | Breed: " + self.breed + " | Independence: " + self.independence + "%"
    }
}

// Usage demonstration
let buddy = Dog("Buddy", "Golden Retriever")
let whiskers = Cat("Whiskers", "Tabby")

print("=== Pet Introduction ===")
print(buddy.get_status())
print(whiskers.get_status())

print("\n=== Pet Activities ===")
buddy.make_sound()
whiskers.make_sound()

buddy.learn_trick("sit")
buddy.learn_trick("roll over")
buddy.perform_trick("sit")
buddy.fetch()

whiskers.climb()
whiskers.knock_over_object("coffee mug")

print("\n=== After Activities ===")
print(buddy.get_status())
print(whiskers.get_status())

// Both animals can still use parent class methods
buddy.eat("dog treats")
whiskers.eat("tuna")
buddy.sleep()
whiskers.sleep()
```

### Advanced Inheritance: The Library Management System

_Let's implement the library management system from our technical documentation, showing professional-level class design:_

```sona
// Base class for all library items
class LibraryItem {
    func init(title, item_id) {
        self.title = title
        self.item_id = item_id
        self.is_checked_out = false
        self.checked_out_by = null
        self.due_date = null
        self.check_out_history = []
    }

    func check_out(patron_name, due_date) {
        if self.is_checked_out {
            return {
                "success": false,
                "message": "Item is already checked out to " + self.checked_out_by
            }
        }

        self.is_checked_out = true
        self.checked_out_by = patron_name
        self.due_date = due_date

        let checkout_record = {
            "patron": patron_name,
            "checkout_date": self.get_current_date(),
            "due_date": due_date
        }
        self.check_out_history = self.check_out_history + [checkout_record]

        return {
            "success": true,
            "message": "Item checked out successfully"
        }
    }

    func return_item() {
        if !self.is_checked_out {
            return {
                "success": false,
                "message": "Item is not currently checked out"
            }
        }

        let return_info = {
            "success": true,
            "message": "Item returned successfully",
            "was_overdue": self.is_overdue(),
            "returned_by": self.checked_out_by
        }

        self.is_checked_out = false
        self.checked_out_by = null
        self.due_date = null

        return return_info
    }

    func is_overdue() {
        if !self.is_checked_out || self.due_date == null {
            return false
        }

        // Simplified date comparison
        let current_date = self.get_current_date()
        return current_date > self.due_date
    }

    func get_current_date() {
        return "2025-06-26"  // Simplified for demo
    }

    func get_info() {
        let status = self.is_checked_out ?
            "Checked out to " + self.checked_out_by + " (due: " + self.due_date + ")" :
            "Available"

        return {
            "title": self.title,
            "id": self.item_id,
            "type": "Library Item",
            "status": status
        }
    }
}

// Specific types of library items
class Book extends LibraryItem {
    func init(title, item_id, author, isbn, pages) {
        super.init(title, item_id)
        self.author = author
        self.isbn = isbn
        self.pages = pages
        self.genre = "General"
    }

    func set_genre(genre) {
        self.genre = genre
    }

    func get_info() {
        let base_info = super.get_info()
        base_info.type = "Book"
        base_info.author = self.author
        base_info.isbn = self.isbn
        base_info.pages = self.pages
        base_info.genre = self.genre
        return base_info
    }

    func get_reading_time_estimate() {
        // Assume 200 words per page, 250 words per minute reading speed
        let words = self.pages * 200
        let minutes = words / 250
        return {
            "pages": self.pages,
            "estimated_hours": minutes / 60,
            "estimated_days": (minutes / 60) / 2  // 2 hours per day
        }
    }
}

class DVD extends LibraryItem {
    func init(title, item_id, director, runtime_minutes, rating) {
        super.init(title, item_id)
        self.director = director
        self.runtime_minutes = runtime_minutes
        self.rating = rating
        self.genre = "General"
    }

    func set_genre(genre) {
        self.genre = genre
    }

    func get_info() {
        let base_info = super.get_info()
        base_info.type = "DVD"
        base_info.director = self.director
        base_info.runtime = self.runtime_minutes + " minutes"
        base_info.rating = self.rating
        base_info.genre = self.genre
        return base_info
    }

    func get_runtime_formatted() {
        let hours = self.runtime_minutes / 60
        let minutes = self.runtime_minutes % 60
        return hours + "h " + minutes + "m"
    }
}

class AudioBook extends LibraryItem {
    func init(title, item_id, author, narrator, duration_hours) {
        super.init(title, item_id)
        self.author = author
        self.narrator = narrator
        self.duration_hours = duration_hours
        self.format = "MP3"
    }

    func get_info() {
        let base_info = super.get_info()
        base_info.type = "AudioBook"
        base_info.author = self.author
        base_info.narrator = self.narrator
        base_info.duration = self.duration_hours + " hours"
        base_info.format = self.format
        return base_info
    }

    func get_listening_schedule(hours_per_day) {
        let days_needed = self.duration_hours / hours_per_day
        return {
            "total_hours": self.duration_hours,
            "hours_per_day": hours_per_day,
            "days_to_complete": days_needed
        }
    }
}

// Library management system
class Library {
    func init(name) {
        self.name = name
        self.items = []
        self.patrons = []
        self.next_item_id = 1000
    }

    func add_book(title, author, isbn, pages) {
        let book = Book(title, self.next_item_id, author, isbn, pages)
        self.items = self.items + [book]
        self.next_item_id = self.next_item_id + 1

        print("Added book: " + title + " by " + author)
        return book
    }

    func add_dvd(title, director, runtime, rating) {
        let dvd = DVD(title, self.next_item_id, director, runtime, rating)
        self.items = self.items + [dvd]
        self.next_item_id = self.next_item_id + 1

        print("Added DVD: " + title + " directed by " + director)
        return dvd
    }

    func add_audiobook(title, author, narrator, duration) {
        let audiobook = AudioBook(title, self.next_item_id, author, narrator, duration)
        self.items = self.items + [audiobook]
        self.next_item_id = self.next_item_id + 1

        print("Added audiobook: " + title + " by " + author)
        return audiobook
    }

    func find_item_by_id(item_id) {
        for item in self.items {
            if item.item_id == item_id {
                return item
            }
        }
        return null
    }

    func find_items_by_title(title) {
        let matches = []
        for item in self.items {
            if item.title == title {
                matches = matches + [item]
            }
        }
        return matches
    }

    func find_available_items() {
        let available = []
        for item in self.items {
            if !item.is_checked_out {
                available = available + [item]
            }
        }
        return available
    }

    func find_overdue_items() {
        let overdue = []
        for item in self.items {
            if item.is_overdue() {
                overdue = overdue + [item]
            }
        }
        return overdue
    }

    func checkout_item(item_id, patron_name, due_date) {
        let item = self.find_item_by_id(item_id)
        if item == null {
            return {
                "success": false,
                "message": "Item not found"
            }
        }

        return item.check_out(patron_name, due_date)
    }

    func return_item(item_id) {
        let item = self.find_item_by_id(item_id)
        if item == null {
            return {
                "success": false,
                "message": "Item not found"
            }
        }

        return item.return_item()
    }

    func get_library_report() {
        let total_items = self.items.length
        let available_items = self.find_available_items().length
        let checked_out_items = total_items - available_items
        let overdue_items = self.find_overdue_items().length

        print("\n=== " + self.name + " Library Report ===")
        print("Total Items: " + total_items)
        print("Available: " + available_items)
        print("Checked Out: " + checked_out_items)
        print("Overdue: " + overdue_items)
        print("=====================================\n")

        return {
            "total": total_items,
            "available": available_items,
            "checked_out": checked_out_items,
            "overdue": overdue_items
        }
    }

    func display_catalog() {
        print("\n=== " + self.name + " Catalog ===")
        for item in self.items {
            let info = item.get_info()
            print("ID: " + info.id + " | " + info.type + " | " + info.title)
            print("  Status: " + info.status)

            if info.author != null {
                print("  Author: " + info.author)
            }
            if info.director != null {
                print("  Director: " + info.director)
            }
            print("---")
        }
        print("==========================\n")
    }
}

// Demonstration of the library system
let city_library = Library("City Public Library")

// Add various items
let book1 = city_library.add_book("The Great Gatsby", "F. Scott Fitzgerald", "978-0-7432-7356-5", 180)
let book2 = city_library.add_book("To Kill a Mockingbird", "Harper Lee", "978-0-06-112008-4", 324)
let dvd1 = city_library.add_dvd("Inception", "Christopher Nolan", 148, "PG-13")
let audiobook1 = city_library.add_audiobook("Dune", "Frank Herbert", "Scott Brick", 21)

book1.set_genre("Classic Literature")
book2.set_genre("Classic Literature")
dvd1.set_genre("Science Fiction")

// Display catalog
city_library.display_catalog()

// Checkout items
let checkout_result = city_library.checkout_item(1000, "Alice Johnson", "2025-07-10")
print("Checkout result: " + checkout_result.message)

let checkout_result2 = city_library.checkout_item(1002, "Bob Smith", "2025-07-03")
print("Checkout result: " + checkout_result2.message)

// Try to checkout the same item again
let duplicate_checkout = city_library.checkout_item(1000, "Charlie Brown", "2025-07-15")
print("Duplicate checkout: " + duplicate_checkout.message)

// Show library report
city_library.get_library_report()

// Return an item
let return_result = city_library.return_item(1000)
print("Return result: " + return_result.message)

// Final report
city_library.get_library_report()
```

## Common Object-Oriented Design Patterns

### Pattern 1: Factory Method

_Creating objects without specifying their exact class_

```sona
class ShapeFactory {
    func create_shape(shape_type, size) {
        if shape_type == "circle" {
            return Circle(size)
        } else if shape_type == "square" {
            return Square(size)
        } else if shape_type == "triangle" {
            return Triangle(size)
        } else {
            return null
        }
    }
}

class Shape {
    func init(size) {
        self.size = size
    }

    func get_area() {
        return 0  // Override in subclasses
    }

    func describe() {
        return "A shape with size " + self.size
    }
}

class Circle extends Shape {
    func get_area() {
        return 3.14159 * self.size * self.size
    }

    func describe() {
        return "A circle with radius " + self.size + " (area: " + self.get_area() + ")"
    }
}

class Square extends Shape {
    func get_area() {
        return self.size * self.size
    }

    func describe() {
        return "A square with side " + self.size + " (area: " + self.get_area() + ")"
    }
}

// Usage
let factory = ShapeFactory()
let circle = factory.create_shape("circle", 5)
let square = factory.create_shape("square", 4)

print(circle.describe())
print(square.describe())
```

### Pattern 2: Observer Pattern

_Objects that need to be notified when something changes_

```sona
class WeatherStation {
    func init() {
        self.temperature = 72
        self.humidity = 50
        self.observers = []
    }

    func add_observer(observer) {
        self.observers = self.observers + [observer]
    }

    func remove_observer(observer) {
        let new_observers = []
        for obs in self.observers {
            if obs != observer {
                new_observers = new_observers + [obs]
            }
        }
        self.observers = new_observers
    }

    func notify_observers() {
        for observer in self.observers {
            observer.update(self.temperature, self.humidity)
        }
    }

    func set_weather(temperature, humidity) {
        self.temperature = temperature
        self.humidity = humidity
        self.notify_observers()
    }
}

class WeatherDisplay {
    func init(name) {
        self.name = name
    }

    func update(temperature, humidity) {
        print(self.name + " Display: " + temperature + "°F, " + humidity + "% humidity")
    }
}

class WeatherAlert {
    func init() {
        self.alert_threshold_temp = 90
    }

    func update(temperature, humidity) {
        if temperature > self.alert_threshold_temp {
            print("ALERT: High temperature warning! " + temperature + "°F")
        }
        if humidity > 80 {
            print("ALERT: High humidity warning! " + humidity + "%")
        }
    }
}

// Usage
let weather_station = WeatherStation()
let home_display = WeatherDisplay("Home")
let mobile_display = WeatherDisplay("Mobile")
let alert_system = WeatherAlert()

weather_station.add_observer(home_display)
weather_station.add_observer(mobile_display)
weather_station.add_observer(alert_system)

weather_station.set_weather(75, 60)  // Normal weather
weather_station.set_weather(95, 85)  // Trigger alerts
```

## Capstone Project: RPG Character System

_Let's build a complete RPG character system that demonstrates all the OOP concepts we've learned:_

```sona
// Base character class
class Character {
    func init(name, character_class) {
        self.name = name
        self.character_class = character_class
        self.level = 1
        self.experience = 0
        self.health = 100
        self.max_health = 100
        self.mana = 50
        self.max_mana = 50
        self.inventory = []
        self.equipped_items = {}
        self.abilities = []
        self.stats = {
            "strength": 10,
            "intelligence": 10,
            "dexterity": 10,
            "constitution": 10
        }
    }

    func gain_experience(amount) {
        self.experience = self.experience + amount
        print(self.name + " gains " + amount + " experience!")

        // Check for level up
        let required_exp = self.level * 100
        if self.experience >= required_exp {
            self.level_up()
        }
    }

    func level_up() {
        self.level = self.level + 1
        self.experience = 0

        // Increase stats and health/mana
        self.max_health = self.max_health + 20
        self.health = self.max_health
        self.max_mana = self.max_mana + 10
        self.mana = self.max_mana

        print("🎉 " + self.name + " leveled up to level " + self.level + "!")
        self.on_level_up()  // Allow subclasses to customize
    }

    func on_level_up() {
        // Override in subclasses for class-specific bonuses
    }

    func take_damage(amount) {
        self.health = self.health - amount
        if self.health < 0 {
            self.health = 0
        }

        print(self.name + " takes " + amount + " damage! (" + self.health + "/" + self.max_health + " HP)")

        if self.health == 0 {
            print(self.name + " has been defeated!")
        }
    }

    func heal(amount) {
        self.health = self.health + amount
        if self.health > self.max_health {
            self.health = self.max_health
        }

        print(self.name + " heals for " + amount + " HP! (" + self.health + "/" + self.max_health + " HP)")
    }

    func use_mana(amount) {
        if self.mana >= amount {
            self.mana = self.mana - amount
            return true
        } else {
            print(self.name + " doesn't have enough mana!")
            return false
        }
    }

    func add_item(item) {
        self.inventory = self.inventory + [item]
        print(self.name + " obtained " + item.name + "!")
    }

    func equip_item(item) {
        if self.can_equip(item) {
            // Unequip current item in that slot if any
            if self.equipped_items[item.slot] != null {
                self.unequip_item(self.equipped_items[item.slot])
            }

            self.equipped_items[item.slot] = item
            self.apply_item_bonuses(item)
            print(self.name + " equipped " + item.name + "!")
        } else {
            print(self.name + " cannot equip " + item.name)
        }
    }

    func can_equip(item) {
        // Check class restrictions, level requirements, etc.
        return item.required_level <= self.level
    }

    func apply_item_bonuses(item) {
        for stat in ["strength", "intelligence", "dexterity", "constitution"] {
            if item.stat_bonuses[stat] != null {
                self.stats[stat] = self.stats[stat] + item.stat_bonuses[stat]
            }
        }

        if item.health_bonus != null {
            self.max_health = self.max_health + item.health_bonus
            self.health = self.health + item.health_bonus
        }

        if item.mana_bonus != null {
            self.max_mana = self.max_mana + item.mana_bonus
            self.mana = self.mana + item.mana_bonus
        }
    }

    func get_character_sheet() {
        print("\n=== " + self.name + " (" + self.character_class + ") ===")
        print("Level: " + self.level + " | Experience: " + self.experience)
        print("Health: " + self.health + "/" + self.max_health)
        print("Mana: " + self.mana + "/" + self.max_mana)
        print("\nStats:")
        print("  Strength: " + self.stats.strength)
        print("  Intelligence: " + self.stats.intelligence)
        print("  Dexterity: " + self.stats.dexterity)
        print("  Constitution: " + self.stats.constitution)

        print("\nAbilities:")
        for ability in self.abilities {
            print("  - " + ability.name + " (Cost: " + ability.mana_cost + " mana)")
        }

        print("\nEquipped Items:")
        if self.equipped_items.weapon != null {
            print("  Weapon: " + self.equipped_items.weapon.name)
        }
        if self.equipped_items.armor != null {
            print("  Armor: " + self.equipped_items.armor.name)
        }

        print("=======================================\n")
    }
}

// Warrior class
class Warrior extends Character {
    func init(name) {
        super.init(name, "Warrior")

        // Warriors start with higher strength and constitution
        self.stats.strength = 15
        self.stats.constitution = 13
        self.max_health = 120
        self.health = 120

        // Starting abilities
        self.abilities = [
            {"name": "Power Strike", "mana_cost": 10, "damage": 25},
            {"name": "Shield Block", "mana_cost": 5, "defense": 10}
        ]
    }

    func on_level_up() {
        // Warriors gain extra strength and constitution on level up
        self.stats.strength = self.stats.strength + 2
        self.stats.constitution = self.stats.constitution + 1
        print("  Warrior bonus: +2 Strength, +1 Constitution")

        if self.level == 3 {
            self.abilities = self.abilities + [
                {"name": "Berserker Rage", "mana_cost": 20, "effect": "Double damage for 3 turns"}
            ]
            print("  New ability learned: Berserker Rage!")
        }
    }

    func power_strike(target) {
        if self.use_mana(10) {
            let damage = 25 + (self.stats.strength * 2)
            print(self.name + " uses Power Strike!")
            target.take_damage(damage)
            return true
        }
        return false
    }
}

// Mage class
class Mage extends Character {
    func init(name) {
        super.init(name, "Mage")

        // Mages start with higher intelligence
        self.stats.intelligence = 15
        self.stats.dexterity = 12
        self.max_mana = 100
        self.mana = 100

        // Starting abilities
        self.abilities = [
            {"name": "Fireball", "mana_cost": 15, "damage": 30},
            {"name": "Heal", "mana_cost": 12, "healing": 25},
            {"name": "Magic Shield", "mana_cost": 8, "defense": 15}
        ]
    }

    func on_level_up() {
        // Mages gain extra intelligence and mana
        self.stats.intelligence = self.stats.intelligence + 2
        self.max_mana = self.max_mana + 15
        self.mana = self.max_mana
        print("  Mage bonus: +2 Intelligence, +15 Max Mana")

        if self.level == 3 {
            self.abilities = self.abilities + [
                {"name": "Lightning Bolt", "mana_cost": 25, "damage": 45}
            ]
            print("  New ability learned: Lightning Bolt!")
        }
    }

    func cast_fireball(target) {
        if self.use_mana(15) {
            let damage = 30 + self.stats.intelligence
            print(self.name + " casts Fireball! 🔥")
            target.take_damage(damage)
            return true
        }
        return false
    }

    func cast_heal(target) {
        if self.use_mana(12) {
            let healing = 25 + (self.stats.intelligence / 2)
            print(self.name + " casts Heal! ✨")
            target.heal(healing)
            return true
        }
        return false
    }
}

// Rogue class
class Rogue extends Character {
    func init(name) {
        super.init(name, "Rogue")

        // Rogues start with higher dexterity
        self.stats.dexterity = 15
        self.stats.intelligence = 12

        // Starting abilities
        self.abilities = [
            {"name": "Sneak Attack", "mana_cost": 8, "damage": 20},
            {"name": "Stealth", "mana_cost": 10, "effect": "Become invisible"},
            {"name": "Lockpicking", "mana_cost": 5, "effect": "Open locked containers"}
        ]
    }

    func on_level_up() {
        // Rogues gain extra dexterity
        self.stats.dexterity = self.stats.dexterity + 2
        self.stats.intelligence = self.stats.intelligence + 1
        print("  Rogue bonus: +2 Dexterity, +1 Intelligence")

        if self.level == 3 {
            self.abilities = self.abilities + [
                {"name": "Poison Strike", "mana_cost": 15, "damage": 15, "effect": "Poison damage over time"}
            ]
            print("  New ability learned: Poison Strike!")
        }
    }

    func sneak_attack(target) {
        if self.use_mana(8) {
            let damage = 20 + self.stats.dexterity
            print(self.name + " performs a Sneak Attack! 🗡️")
            target.take_damage(damage)
            return true
        }
        return false
    }
}

// Equipment system
class Item {
    func init(name, item_type, required_level) {
        self.name = name
        self.item_type = item_type
        self.required_level = required_level
        self.stat_bonuses = {}
        self.health_bonus = 0
        self.mana_bonus = 0
        self.slot = item_type  // "weapon", "armor", "accessory"
    }

    func add_stat_bonus(stat, amount) {
        self.stat_bonuses[stat] = amount
    }

    func set_health_bonus(amount) {
        self.health_bonus = amount
    }

    func set_mana_bonus(amount) {
        self.mana_bonus = amount
    }
}

// Combat system
class Combat {
    func init(attacker, defender) {
        self.attacker = attacker
        self.defender = defender
        self.turn = 1
    }

    func start_combat() {
        print("\n🗡️  COMBAT BEGINS! 🗡️")
        print(self.attacker.name + " vs " + self.defender.name)

        while self.attacker.health > 0 && self.defender.health > 0 {
            print("\n--- Turn " + self.turn + " ---")

            // Attacker's turn
            self.execute_turn(self.attacker, self.defender)

            if self.defender.health <= 0 {
                print("\n🏆 " + self.attacker.name + " wins!")
                self.attacker.gain_experience(50)
                break
            }

            // Defender's turn
            self.execute_turn(self.defender, self.attacker)

            if self.attacker.health <= 0 {
                print("\n🏆 " + self.defender.name + " wins!")
                self.defender.gain_experience(50)
                break
            }

            self.turn = self.turn + 1
        }
    }

    func execute_turn(active_character, target) {
        // Simple AI: Use special abilities if available, otherwise basic attack
        if active_character.character_class == "Warrior" && active_character.mana >= 10 {
            active_character.power_strike(target)
        } else if active_character.character_class == "Mage" && active_character.mana >= 15 {
            active_character.cast_fireball(target)
        } else if active_character.character_class == "Rogue" && active_character.mana >= 8 {
            active_character.sneak_attack(target)
        } else {
            // Basic attack
            let damage = 10 + (active_character.stats.strength / 2)
            print(active_character.name + " attacks for " + damage + " damage!")
            target.take_damage(damage)
        }
    }
}

// Game demonstration
print("=== RPG Character System Demo ===\n")

// Create characters
let aragorn = Warrior("Aragorn")
let gandalf = Mage("Gandalf")
let legolas = Rogue("Legolas")

// Create some equipment
let iron_sword = Item("Iron Sword", "weapon", 1)
iron_sword.add_stat_bonus("strength", 3)

let wizard_staff = Item("Wizard Staff", "weapon", 1)
wizard_staff.add_stat_bonus("intelligence", 4)
wizard_staff.set_mana_bonus(20)

let leather_armor = Item("Leather Armor", "armor", 1)
leather_armor.set_health_bonus(15)
leather_armor.add_stat_bonus("dexterity", 2)

// Equip items
aragorn.equip_item(iron_sword)
gandalf.equip_item(wizard_staff)
legolas.equip_item(leather_armor)

// Show character sheets
aragorn.get_character_sheet()
gandalf.get_character_sheet()
legolas.get_character_sheet()

// Simulate some combat
let battle1 = Combat(aragorn, legolas)
battle1.start_combat()

// Heal characters and level them up
aragorn.heal(100)
legolas.heal(100)
aragorn.gain_experience(150)  // Should level up
legolas.gain_experience(150)

// Show updated character sheets
print("\n=== After Combat and Leveling ===")
aragorn.get_character_sheet()
legolas.get_character_sheet()
```

## Chapter Summary

### Key Concepts Mastered

-   **Classes and Objects**: Blueprints and instances modeling real-world entities
-   **Properties and Methods**: Data and behaviors that define objects
-   **The `self` Keyword**: Instance reference for accessing object properties and methods
-   **Inheritance**: Building related classes through parent-child relationships
-   **Method Overriding**: Customizing inherited behavior for specific classes
-   **Design Patterns**: Factory, Observer, and other professional patterns
-   **Real-World Modeling**: Library management system and RPG character system

### Skills Acquired

-   [ ] Design classes that model real-world entities
-   [ ] Implement inheritance hierarchies effectively
-   [ ] Use polymorphism to write flexible code
-   [ ] Apply object-oriented design patterns
-   [ ] Build complex systems with multiple interacting classes
-   [ ] Debug object-oriented code systematically

### Professional Context

Object-oriented programming is essential in modern software development:

-   **Web applications**: Models for users, products, orders
-   **Mobile apps**: UI components, data models, service classes
-   **Games**: Characters, items, game mechanics
-   **Enterprise software**: Business entities, workflows, integrations
-   **System architecture**: Modular, maintainable code organization

### Next Steps

In Chapter 7, we'll explore working with external data - files, APIs, and databases. The object-oriented skills you've learned will be crucial for modeling and managing this external information effectively.

---

_Andre's Final Thoughts: Object-oriented programming is like learning to see the world through a programmer's eyes. Once you master this way of thinking, you'll find yourself naturally organizing complex problems into manageable, reusable pieces. Every great application starts with well-designed objects that model the real world clearly and effectively._
