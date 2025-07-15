# 🔄 Loops and Repetition - Automate Everything!

## Welcome to Automation! 🤖

**Perfect for all ages 12-55+** - This guide shows you how to make your programs do repetitive tasks automatically. Whether you're a visual learner, need step-by-step explanations, or learn best through hands-on practice, we'll make loops easy to understand!

---

## 🎯 What You'll Learn

By the end of this guide, you'll be able to:
- ✅ Use `repeat` statements to automate repetitive tasks
- ✅ Loop through lists and collections
- ✅ Create counting loops and complex patterns
- ✅ Build efficient programs that save time and effort
- ✅ Debug loop errors with confidence

---

## 🌟 Why Loops Matter

Imagine you need to:
- **Send 100 birthday invitations** - Would you write 100 separate lines of code?
- **Check 1000 student grades** - Would you copy and paste the same code 1000 times?
- **Count from 1 to 50** - Would you write 50 `show` statements?

**NO!** That's where loops come in. They let you write code once and run it many times.

---

## 🔄 Basic Repeat Loop

The simplest loop repeats code a specific number of times:

```sona
think "Printing a welcome message 5 times"
repeat 5 times:
    show "Welcome to Sona programming!"
    show "You're doing great!"
```

**What this does:**
1. **Repeats 5 times** - the number you specify
2. **Runs indented code** - everything indented after the colon
3. **Stops automatically** - after 5 repetitions

### **🧠 For Neurodivergent Learners**
**Remember the pattern**: `repeat [number] times:`
- The colon `:` is always needed
- Indent the code you want to repeat
- The loop stops automatically when done

---

## 📋 Looping Through Lists

You can loop through each item in a list:

```sona
think "Greeting each friend individually"
friends = ["Alice", "Bob", "Charlie", "Diana"]

repeat for each friend in friends:
    show "Hello, " + friend + "!"
    show "Nice to see you!"
```

**Output:**
```
Hello, Alice!
Nice to see you!
Hello, Bob!
Nice to see you!
Hello, Charlie!
Nice to see you!
Hello, Diana!
Nice to see you!
```

---

## 🔢 Counting Loops

Loop through numbers in a range:

```sona
think "Counting from 1 to 10"
repeat for i from 1 to 10:
    show "Count: " + i

think "Counting backwards from 10 to 1"
repeat for i from 10 to 1:
    show "Countdown: " + i
```

**Different counting patterns:**
```sona
# Count by 2s
repeat for i from 2 to 20 step 2:
    show "Even number: " + i

# Count by 5s
repeat for i from 5 to 50 step 5:
    show "Multiple of 5: " + i
```

---

## 🎯 Real-World Examples

### **Example 1: Grade Processor**
```sona
think "Processing student grades"
grades = [85, 92, 78, 95, 88, 76, 90]
total = 0
passing_count = 0

repeat for each grade in grades:
    show "Processing grade: " + grade
    
    # Add to total
    calculate total = total + grade
    
    # Check if passing
    when grade >= 70:
        calculate passing_count = passing_count + 1
        show "✅ Passing grade"
    else:
        show "❌ Failing grade"

# Calculate average
calculate average = total / grades.length
show "Class average: " + average
show "Passing students: " + passing_count + "/" + grades.length
```

### **Example 2: Shopping List Manager**
```sona
think "Managing shopping list with prices"
items = ["milk", "bread", "eggs", "cheese"]
prices = [3.50, 2.25, 4.00, 5.75]
total_cost = 0

show "=== Shopping List ==="
repeat for i from 0 to items.length - 1:
    item = items[i]
    price = prices[i]
    
    show item + ": $" + price
    calculate total_cost = total_cost + price

show "Total cost: $" + total_cost

when total_cost > 20:
    show "💰 Expensive shopping trip!"
else:
    show "💸 Reasonable shopping trip"
```

### **Example 3: Pattern Generator**
```sona
think "Creating visual patterns"
repeat for row from 1 to 5:
    pattern = ""
    
    repeat for col from 1 to row:
        pattern = pattern + "⭐"
    
    show pattern
```

**Output:**
```
⭐
⭐⭐
⭐⭐⭐
⭐⭐⭐⭐
⭐⭐⭐⭐⭐
```

---

## 🎨 Accessibility Features

### **🧠 For ADHD/Executive Function**
Use thinking blocks to track your progress:
```sona
think "Starting loop to process 10 items"
repeat for i from 1 to 10:
    think "Processing item " + i + " of 10"
    # Your code here
    think "Completed item " + i
```

### **👁️ For Visual Accessibility**
Use clear indentation and spacing:
```sona
# Good: Clear structure
repeat for each item in shopping_list:
    show "Item: " + item
    calculate total = total + item.price
    show "Running total: $" + total

# Avoid: Confusing structure
repeat for each item in shopping_list: show item; calculate total = total + item.price
```

### **🎧 For Screen Reader Users**
Use descriptive variable names:
```sona
# Good: Clear when spoken
repeat for each student_name in class_roster:
    show "Checking attendance for " + student_name

# Avoid: Unclear when spoken
repeat for each x in y:
    show x
```

---

## 🚀 Building a Complete Loop Program

Let's build a **Personal Habit Tracker**:

```sona
think "Personal Habit Tracker"
show "=== 30-Day Habit Tracker ==="

# Define habits to track
habits = ["exercise", "read", "drink water", "meditate"]
days = ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"]

# Simulate tracking for one week
habit_data = {
    "exercise": [true, false, true, true, false, true, false],
    "read": [true, true, false, true, true, false, true],
    "drink water": [true, true, true, true, true, true, true],
    "meditate": [false, true, false, true, false, true, false]
}

# Process each habit
repeat for each habit in habits:
    show "--- " + habit.upper() + " ---"
    completed_days = 0
    
    repeat for day_index from 0 to 6:
        day = days[day_index]
        completed = habit_data[habit][day_index]
        
        when completed:
            show day + ": ✅ Done"
            calculate completed_days = completed_days + 1
        else:
            show day + ": ❌ Missed"
    
    # Calculate success rate
    calculate success_rate = (completed_days / 7) * 100
    show "Success rate: " + success_rate + "%"
    
    when success_rate >= 80:
        show "🎉 Excellent habit!"
    when success_rate >= 60:
        show "👍 Good progress!"
    else:
        show "💪 Room for improvement!"
    
    show ""  # Empty line for spacing

show "=== Weekly Summary Complete ==="
```

---

## 🔧 Common Loop Patterns

### **Pattern 1: Accumulation**
```sona
# Building up a total
total = 0
repeat for each number in numbers:
    calculate total = total + number
```

### **Pattern 2: Finding**
```sona
# Looking for something specific
found = false
repeat for each item in items:
    when item == "target":
        found = true
        break  # Stop the loop
```

### **Pattern 3: Filtering**
```sona
# Collecting items that match criteria
results = []
repeat for each item in items:
    when item.price < 10:
        results.append(item)
```

### **Pattern 4: Counting**
```sona
# Counting items that meet criteria
count = 0
repeat for each grade in grades:
    when grade >= 90:
        calculate count = count + 1
```

---

## 🆘 Common Mistakes and Solutions

### **Mistake 1: Forgetting the Colon**
```sona
# Wrong
repeat 5 times
    show "Hello"

# Right
repeat 5 times:
    show "Hello"
```

### **Mistake 2: Wrong Indentation**
```sona
# Wrong
repeat 5 times:
show "Hello"

# Right
repeat 5 times:
    show "Hello"
```

### **Mistake 3: Off-by-One Errors**
```sona
# Wrong (goes too far)
repeat for i from 0 to items.length:
    show items[i]  # Error on last item

# Right
repeat for i from 0 to items.length - 1:
    show items[i]
```

---

## 🎯 Practice Exercises

### **Exercise 1: Simple Repetition**
```sona
think "Practice: Print your name 10 times"
name = "Your Name"

# Add your loop here
repeat 10 times:
    show "My name is " + name
```

### **Exercise 2: List Processing**
```sona
think "Practice: Process a list of ages"
ages = [12, 16, 18, 21, 25, 30, 45, 55]

# Add your loop here to categorize ages
repeat for each age in ages:
    # Add logic to categorize: child, teen, adult, senior
    pass
```

### **Exercise 3: Counting Challenge**
```sona
think "Practice: Create a multiplication table"
number = 7

# Add your loop here to show: 7 x 1 = 7, 7 x 2 = 14, etc.
repeat for i from 1 to 10:
    # Add your code here
    pass
```

---

## 🌟 Advanced Loop Features

### **Breaking Out of Loops**
```sona
repeat for each item in items:
    when item == "stop":
        break  # Exit the loop immediately
    show item
```

### **Skipping Iterations**
```sona
repeat for each number in numbers:
    when number < 0:
        continue  # Skip negative numbers
    show "Positive number: " + number
```

### **Nested Loops**
```sona
# Loop within a loop
repeat for row from 1 to 3:
    repeat for col from 1 to 3:
        show "Row " + row + ", Column " + col
```

---

## 🌟 What's Next?

Now that you understand loops, you're ready to:

1. **Learn about Functions** - [Functions](Functions.md)
2. **Build Your First Project** - [First Project](First-Project.md)
3. **Explore Data Structures** - [Variables and Data](Variables-and-Data.md)

**Remember:**
- **Start simple** - Basic repeat loops first
- **Use thinking blocks** - Track your progress
- **Test with small data** - Make sure loops work correctly
- **Practice patterns** - Accumulation, finding, filtering, counting

---

## 🎉 Congratulations!

**You now know how to automate repetitive tasks!** Loops are one of the most powerful features in programming. They save you time and make your programs much more efficient.

**Keep practicing!** Try different types of loops, combine them with decisions, and see what amazing automation you can create.

---

*This guide is constantly updated based on feedback from learners of all ages. Have questions or suggestions? Let us know!*
