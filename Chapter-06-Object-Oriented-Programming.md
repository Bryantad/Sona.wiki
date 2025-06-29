# Chapter 6: Object-Oriented Programming in Sona

_Andre's Note: Welcome to one of my favorite aspects of Sona! Object-oriented programming is like learning to think about code the way you naturally think about the world. Everything around you - your car, your phone, your pet - has properties (characteristics) and behaviors (actions). OOP lets us model this natural way of thinking in our programs._

## Learning Objectives

By the end of this chapter, you will:

-   [ ] Understand classes and objects as models of real-world entities
-   [ ] Create classes with properties and methods
-   [ ] Use inheritance to build related classes efficiently
-   [ ] Implement the library management system from our technical documentation
-   [ ] Apply common object-oriented design patterns
-   [ ] Build a complete RPG character system as your capstone project

## Visual Chapter Map

```
Object-Oriented Programming Journey
├── Classes and Objects
│   ├── Defining classes
│   ├── Creating instances
│   └── Properties and methods
├── The `self` Keyword
│   ├── Instance reference
│   ├── Method access
│   └── Property manipulation
├── Inheritance
│   ├── Parent-child relationships
│   ├── Method overriding
│   └── Code reuse patterns
├── Real-World Modeling
│   ├── Library management system
│   ├── Design patterns
│   └── Professional architecture
└── Capstone Project
    └── RPG Character System
```

## Andre's Philosophy: Modeling the Real World in Code

_When I designed Sona's object system, I wanted it to feel as natural as describing objects in the real world. Think about how you'd describe your car to a friend:_

"My car is a red Honda Civic. It can start, stop, and play music. It has 4 doors and gets about 30 miles per gallon."

In that description, you naturally identified:

-   **Properties**: red, Honda, Civic, 4 doors, 30 mpg
-   **Behaviors**: start, stop, play music

This is exactly how we think about objects in programming!

```sona
class Car {
    func init(make, model, color, doors, mpg) {
        self.make = make
        self.model = model
        self.color = color
        self.doors = doors
        self.mpg = mpg
        self.is_running = false
        self.current_song = null
    }

    func start() {
        if !self.is_running {
            self.is_running = true
            print("The " + self.color + " " + self.make + " " + self.model + " roars to life!")
        } else {
            print("Car is already running.")
        }
    }

    func stop() {
        if self.is_running {
            self.is_running = false
            print("Engine stops.")
        } else {
            print("Car is already stopped.")
        }
    }

    func play_music(song) {
        if self.is_running {
            self.current_song = song
            print("Now playing: " + song)
        } else {
            print("Start the car first!")
        }
    }

    func get_info() {
        return self.color + " " + self.make + " " + self.model +
               " (" + self.doors + " doors, " + self.mpg + " mpg)"
    }
}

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
        // Simplified account number generation
        return "ACC" + (1000 + self.balance)  // In real life, this would be more sophisticated
    }

    func deposit(amount) {
        if amount > 0 {
            self.balance = self.balance + amount
            self.transaction_history = self.transaction_history + [
                {"type": "deposit", "amount": amount, "new_balance": self.balance}
            ]
            print("Deposited $" + amount + ". New balance: $" + self.balance)
        } else {
            print("Deposit amount must be positive.")
        }
    }

    func withdraw(amount) {
        if amount > 0 {
            if amount <= self.balance {
                self.balance = self.balance - amount
                self.transaction_history = self.transaction_history + [
                    {"type": "withdrawal", "amount": amount, "new_balance": self.balance}
                ]
                print("Withdrew $" + amount + ". New balance: $" + self.balance)
            } else {
                print("Insufficient funds. Current balance: $" + self.balance)
            }
        } else {
            print("Withdrawal amount must be positive.")
        }
    }

    func get_statement() {
        print("\n=== Account Statement ===")
        print("Owner: " + self.owner)
        print("Account: " + self.account_number)
        print("Current Balance: $" + self.balance)
        print("\nTransaction History:")

        for transaction in self.transaction_history {
            print("  " + transaction.type + ": $" + transaction.amount +
                  " (Balance: $" + transaction.new_balance + ")")
        }
        print("========================\n")
    }
}

// Creating instances (objects) from the blueprint
let alice_account = BankAccount("Alice Johnson", 1000)
let bob_account = BankAccount("Bob Smith", 500)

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
