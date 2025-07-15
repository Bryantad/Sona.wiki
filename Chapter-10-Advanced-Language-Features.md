# Chapter 10: Advanced Language Features

## 🌟 Welcome to Advanced Programming Mastery!

**Ages 12-55+** | **All Learning Styles Welcome** | **Neurodivergent-Friendly**

---

## 🎯 Chapter Overview

Congratulations on reaching the advanced features of Sona! Whether you're 12 years old ready to explore sophisticated programming concepts or 55+ looking to master professional techniques, this chapter will take your skills to the next level. We'll explore the sophisticated features that make Sona special for building enterprise-grade applications.

### 🧠 This Chapter Supports:

- **🔄 ADHD**: Systematic approaches, clear examples, progress tracking
- **🎨 Autism**: Logical patterns, predictable structure, detailed explanations
- **📚 Learning Disabilities**: Step-by-step guidance, visual examples, plain language
- **🎯 Executive Function**: Organized methodologies, clear workflows, structured learning
- **👁️ Visual Processing**: Clean code examples, logical flow, visual diagrams
- **🎧 Auditory Processing**: Screen reader friendly, clear explanations, descriptive headings

---

## 📋 Learning Objectives

By the end of this chapter, you will:

- ✅ Master Sona's advanced object system with property descriptors and metaclasses
- ✅ Implement custom memory management and optimization techniques
- ✅ Create sophisticated error handling with recovery patterns
- ✅ Use metaprogramming effectively for code generation and DSLs
- ✅ Profile and optimize performance for production systems
- ✅ Build enterprise-grade applications with professional patterns

### 🎯 Progress Tracking
```
Chapter 10 Progress: [░░░░░░░░░░] 0% Complete
├── 🏗️ Advanced Object System (0/3 sections)
├── 💾 Memory Management (0/3 sections)
├── 🛡️ Error Handling Patterns (0/3 sections)
├── 🎨 Metaprogramming (0/3 sections)
├── ⚡ Performance Optimization (0/3 sections)
└── 🏆 Real-World Application (0/1 project)
```

---

## 🗺️ Visual Chapter Map

```
🚀 Advanced Programming Journey
├── 🏗️ Advanced Object System
│   ├── 🔧 Property descriptors and accessors
│   ├── 🎭 Dynamic object modification
│   └── 🏭 Object lifecycle management
├── 💾 Memory Management
│   ├── 🎯 Custom allocators
│   ├── 📊 Memory profiling
│   └── 🔄 Garbage collection optimization
├── 🛡️ Error Handling Patterns
│   ├── 🔄 Retry strategies
│   ├── 🛠️ Fallback mechanisms
│   └── 📈 Recovery patterns
├── 🎨 Metaprogramming
│   ├── 💻 Code generation
│   ├── 📝 Domain-specific languages
│   └── 🔌 API builders
└── ⚡ Performance Optimization
    ├── 📊 Profiling tools
    ├── 🎯 Bottleneck identification
    └── 🚀 Optimization strategies
```

---

## 💡 Advanced Programming Philosophy

### 🤔 Why Advanced Features Matter

Advanced programming features aren't just about showing off - they're about:
- 🛡️ **Reliability**: Building systems that handle edge cases gracefully
- 📈 **Scalability**: Creating code that performs well under load
- 🔧 **Maintainability**: Writing code that's easy to understand and modify
- 🎯 **Flexibility**: Building systems that adapt to changing requirements
- 💪 **Professional Quality**: Creating production-ready applications

### 🧠 Learning Path Options

**Choose your learning style:**

1. **🎯 Expert Track** (Ages 18-55): Deep dive into advanced concepts
2. **📚 Methodical Learner** (Ages 12-55): Follow step-by-step progression
3. **🔄 ADHD-Friendly** (All ages): Use systematic approaches with clear checkpoints
4. **🎨 Autism-Friendly** (All ages): Focus on logical patterns and predictable structure
5. **🎧 Audio Learner** (All ages): Read explanations aloud or use screen reader

---

## 🏗️ Advanced Object System: Building Sophisticated Applications

### 🎯 Section Goal
Master Sona's advanced object system to create flexible, maintainable, and professional applications.

### 🔧 Property Descriptors and Dynamic Behavior

```sona
think "Property descriptors give you fine-grained control over object behavior"

class SmartProperty:
    function __init__(default_value, validator, on_change):
        self.default_value = default_value
        self.validator = validator
        self.on_change = on_change
        self.value = default_value
    
    function get(instance):
        show "📖 Reading property value: " + str(self.value)
        return self.value
    
    function set(instance, new_value):
        show "📝 Setting property value: " + str(new_value)
        
        think "Step 1: Validate new value"
        when self.validator:
            validation_result = self.validator(new_value)
            when not validation_result.is_valid:
                show "❌ Validation failed: " + validation_result.error
                raise ValueError("Invalid value: " + validation_result.error)
        
        think "Step 2: Store old value for change notification"
        old_value = self.value
        
        think "Step 3: Set new value"
        self.value = new_value
        
        think "Step 4: Notify change listeners"
        when self.on_change:
            self.on_change(instance, old_value, new_value)
    
    function delete(instance):
        show "🗑️ Deleting property, resetting to default"
        self.value = self.default_value

class ConfigurationSystem:
    function __init__():
        self.properties = {}
        self.change_listeners = []
    
    function add_property(name, default_value, validator, description):
        think "Create a smart property with validation and change tracking"
        
        property_descriptor = SmartProperty(
            default_value,
            validator,
            function(instance, old_val, new_val):
                self.notify_property_changed(name, old_val, new_val)
        )
        
        self.properties[name] = {
            "descriptor": property_descriptor,
            "description": description,
            "created_at": get_current_timestamp()
        }
        
        think "Dynamically add getter and setter methods"
        self.create_property_methods(name)
        
        show "✅ Property '" + name + "' created: " + description
    
    function create_property_methods(property_name):
        think "Dynamically create getter method"
        getter_name = "get_" + property_name
        self[getter_name] = function():
            return self.properties[property_name]["descriptor"].get(self)
        
        think "Dynamically create setter method"
        setter_name = "set_" + property_name
        self[setter_name] = function(value):
            self.properties[property_name]["descriptor"].set(self, value)
        
        think "Create property access through dot notation"
        self.define_property_access(property_name)
    
    function define_property_access(property_name):
        think "Enable direct property access like: config.database_port = 5432"
        property_info = self.properties[property_name]
        
        # This creates dynamic property access
        self.__define_property__(property_name, {
            "get": function():
                return property_info["descriptor"].get(self)
            "set": function(value):
                property_info["descriptor"].set(self, value)
        })
    
    function notify_property_changed(property_name, old_value, new_value):
        show "🔄 Property '" + property_name + "' changed from " + str(old_value) + " to " + str(new_value)
        
        for listener in self.change_listeners:
            try:
                listener(property_name, old_value, new_value)
            except error:
                show "⚠️ Change listener failed: " + str(error)
    
    function add_change_listener(listener_function):
        self.change_listeners.append(listener_function)
    
    function get_all_properties():
        result = {}
        for name, info in self.properties.items():
            result[name] = {
                "value": info["descriptor"].value,
                "description": info["description"],
                "created_at": info["created_at"]
            }
        return result
    
    function validate_all():
        think "Validate all current property values"
        errors = []
        
        for name, info in self.properties.items():
            descriptor = info["descriptor"]
            when descriptor.validator:
                validation_result = descriptor.validator(descriptor.value)
                when not validation_result.is_valid:
                    errors.append(name + ": " + validation_result.error)
        
        when len(errors) > 0:
            show "❌ Validation errors found:"
            for error in errors:
                show "  • " + error
            return False
        
        show "✅ All properties are valid"
        return True

think "Let's create some useful validators"

function create_port_validator():
    return function(value):
        when not isinstance(value, int):
            return {"is_valid": False, "error": "Port must be an integer"}
        when value < 1 or value > 65535:
            return {"is_valid": False, "error": "Port must be between 1 and 65535"}
        return {"is_valid": True}

function create_string_validator(min_length, max_length):
    return function(value):
        when not isinstance(value, str):
            return {"is_valid": False, "error": "Value must be a string"}
        when len(value) < min_length:
            return {"is_valid": False, "error": "String too short (minimum " + str(min_length) + " characters)"}
        when len(value) > max_length:
            return {"is_valid": False, "error": "String too long (maximum " + str(max_length) + " characters)"}
        return {"is_valid": True}

function create_email_validator():
    return function(value):
        when not isinstance(value, str):
            return {"is_valid": False, "error": "Email must be a string"}
        when "@" not in value or "." not in value:
            return {"is_valid": False, "error": "Invalid email format"}
        return {"is_valid": True}

think "Let's use our advanced configuration system"

app_config = ConfigurationSystem()

think "Add change listener for debugging"
app_config.add_change_listener(function(property_name, old_value, new_value):
    show "🔍 Debug: " + property_name + " changed"
    show "    Old: " + str(old_value)
    show "    New: " + str(new_value)
)

think "Create configuration properties with validation"
app_config.add_property("database_port", 5432, create_port_validator(), "Database connection port")
app_config.add_property("app_name", "MyApp", create_string_validator(3, 50), "Application name")
app_config.add_property("admin_email", "admin@example.com", create_email_validator(), "Administrator email")
app_config.add_property("debug_mode", False, None, "Enable debug logging")

think "Test the configuration system"
show "📋 Initial configuration:"
for name, info in app_config.get_all_properties().items():
    show "  " + name + ": " + str(info["value"]) + " (" + info["description"] + ")"

think "Test property access and validation"
try:
    app_config.database_port = 3306  # Valid
    show "✅ Database port set successfully"
except error:
    show "❌ Error setting database port: " + str(error)

try:
    app_config.database_port = 99999  # Invalid
    show "❌ This should not appear"
except error:
    show "✅ Validation correctly rejected invalid port: " + str(error)

try:
    app_config.admin_email = "invalid-email"  # Invalid
    show "❌ This should not appear"
except error:
    show "✅ Validation correctly rejected invalid email: " + str(error)

think "Test using the dynamic getter/setter methods"
app_config.set_app_name("Advanced Sona App")
current_name = app_config.get_app_name()
show "🎯 App name via methods: " + current_name

think "Validate all properties"
app_config.validate_all()

show "📊 Final configuration:"
for name, info in app_config.get_all_properties().items():
    show "  " + name + ": " + str(info["value"])
```

### 🎭 Dynamic Object Modification

```sona
think "Dynamic object modification allows runtime flexibility"

class DynamicObject:
    function __init__(initial_data):
        self.data = initial_data or {}
        self.methods = {}
        self.property_history = {}
    
    function add_method(method_name, method_function):
        think "Add a method to the object at runtime"
        self.methods[method_name] = method_function
        
        think "Make method accessible as object attribute"
        self[method_name] = function(*args, **kwargs):
            return method_function(self, *args, **kwargs)
        
        show "🔧 Method '" + method_name + "' added to object"
    
    function add_property(property_name, initial_value, getter, setter):
        think "Add a property with custom getter/setter"
        self.data[property_name] = initial_value
        self.property_history[property_name] = [initial_value]
        
        think "Create property access"
        self.__define_property__(property_name, {
            "get": function():
                when getter:
                    return getter(self, self.data[property_name])
                return self.data[property_name]
            "set": function(value):
                old_value = self.data[property_name]
                when setter:
                    processed_value = setter(self, value, old_value)
                    self.data[property_name] = processed_value
                else:
                    self.data[property_name] = value
                
                think "Track property changes"
                self.property_history[property_name].append(self.data[property_name])
        })
        
        show "📝 Property '" + property_name + "' added to object"
    
    function get_property_history(property_name):
        return self.property_history.get(property_name, [])
    
    function remove_method(method_name):
        when method_name in self.methods:
            del self.methods[method_name]
            del self[method_name]
            show "🗑️ Method '" + method_name + "' removed from object"
    
    function remove_property(property_name):
        when property_name in self.data:
            del self.data[property_name]
            del self.property_history[property_name]
            self.__delete_property__(property_name)
            show "🗑️ Property '" + property_name + "' removed from object"
    
    function clone():
        think "Create a copy of this dynamic object"
        cloned = DynamicObject(self.data.copy())
        
        think "Copy methods"
        for method_name, method_func in self.methods.items():
            cloned.add_method(method_name, method_func)
        
        think "Copy property history"
        cloned.property_history = {}
        for prop_name, history in self.property_history.items():
            cloned.property_history[prop_name] = history.copy()
        
        return cloned
    
    function to_dict():
        return {
            "data": self.data,
            "methods": list(self.methods.keys()),
            "property_history": self.property_history
        }

think "Let's create a flexible user profile system"

user_profile = DynamicObject({"name": "John Doe", "age": 30})

think "Add methods dynamically"
user_profile.add_method("greet", function(self, greeting):
    return greeting + ", I'm " + self.name + " and I'm " + str(self.age) + " years old!"
)

user_profile.add_method("have_birthday", function(self):
    old_age = self.age
    self.age += 1
    return "Happy birthday! I'm now " + str(self.age) + " (was " + str(old_age) + ")"
)

think "Add properties with custom behavior"
user_profile.add_property("email", "john@example.com", 
    function(self, value):  # Custom getter
        return "📧 " + value
    ,
    function(self, new_value, old_value):  # Custom setter
        show "📬 Email changed from " + old_value + " to " + new_value
        return new_value.lower()  # Always store lowercase
)

user_profile.add_property("score", 0,
    None,  # No custom getter
    function(self, new_value, old_value):  # Custom setter with validation
        when new_value < 0:
            show "⚠️ Score cannot be negative, setting to 0"
            return 0
        when new_value > 100:
            show "⚠️ Score cannot exceed 100, setting to 100"
            return 100
        return new_value
)

think "Test the dynamic object"
show "👋 " + user_profile.greet("Hello")

user_profile.email = "JOHN.DOE@EXAMPLE.COM"  # Will be converted to lowercase
show "📧 Email: " + user_profile.email

user_profile.score = 150  # Will be clamped to 100
show "🎯 Score: " + str(user_profile.score)

user_profile.score = -10  # Will be set to 0
show "🎯 Score: " + str(user_profile.score)

user_profile.score = 85  # Valid score
show "🎯 Score: " + str(user_profile.score)

show "🎂 " + user_profile.have_birthday()

think "Check property history"
score_history = user_profile.get_property_history("score")
show "📊 Score history: " + str(score_history)

think "Clone the object"
cloned_profile = user_profile.clone()
cloned_profile.name = "Jane Doe"
show "👥 Original name: " + user_profile.name
show "👥 Cloned name: " + cloned_profile.name

think "Show object summary"
show "📋 User profile summary:"
profile_dict = user_profile.to_dict()
show "  Data: " + str(profile_dict["data"])
show "  Methods: " + str(profile_dict["methods"])
```

### 🏭 Advanced Object Lifecycle Management

```sona
think "Professional applications need sophisticated object lifecycle management"

class LifecycleManager:
    function __init__():
        self.objects = {}
        self.lifecycle_hooks = {
            "before_create": [],
            "after_create": [],
            "before_update": [],
            "after_update": [],
            "before_delete": [],
            "after_delete": []
        }
        self.object_counter = 0
    
    function add_lifecycle_hook(event, hook_function):
        when event in self.lifecycle_hooks:
            self.lifecycle_hooks[event].append(hook_function)
            show "🔗 Added lifecycle hook for '" + event + "'"
        else:
            show "❌ Invalid lifecycle event: " + event
    
    function execute_hooks(event, object_instance, *args):
        show "🔄 Executing " + event + " hooks for object " + str(object_instance.id)
        
        for hook in self.lifecycle_hooks[event]:
            try:
                hook(object_instance, *args)
            except error:
                show "⚠️ Lifecycle hook failed: " + str(error)
    
    function create_object(object_type, initial_data):
        self.object_counter += 1
        object_id = self.object_counter
        
        think "Create object instance"
        obj = ManagedObject(object_id, object_type, initial_data, self)
        
        think "Execute before_create hooks"
        self.execute_hooks("before_create", obj)
        
        think "Register object"
        self.objects[object_id] = obj
        
        think "Execute after_create hooks"
        self.execute_hooks("after_create", obj)
        
        show "✅ Created " + object_type + " object with ID " + str(object_id)
        return obj
    
    function update_object(object_id, updates):
        when object_id not in self.objects:
            show "❌ Object not found: " + str(object_id)
            return False
        
        obj = self.objects[object_id]
        
        think "Execute before_update hooks"
        self.execute_hooks("before_update", obj, updates)
        
        think "Apply updates"
        old_data = obj.data.copy()
        for key, value in updates.items():
            obj.data[key] = value
        
        obj.last_updated = get_current_timestamp()
        
        think "Execute after_update hooks"
        self.execute_hooks("after_update", obj, old_data, updates)
        
        show "✅ Updated object " + str(object_id)
        return True
    
    function delete_object(object_id):
        when object_id not in self.objects:
            show "❌ Object not found: " + str(object_id)
            return False
        
        obj = self.objects[object_id]
        
        think "Execute before_delete hooks"
        self.execute_hooks("before_delete", obj)
        
        think "Remove object"
        del self.objects[object_id]
        
        think "Execute after_delete hooks"
        self.execute_hooks("after_delete", obj)
        
        show "✅ Deleted object " + str(object_id)
        return True
    
    function get_object(object_id):
        return self.objects.get(object_id)
    
    function get_all_objects():
        return list(self.objects.values())
    
    function get_stats():
        type_counts = {}
        for obj in self.objects.values():
            type_counts[obj.object_type] = type_counts.get(obj.object_type, 0) + 1
        
        return {
            "total_objects": len(self.objects),
            "object_types": type_counts,
            "next_id": self.object_counter + 1
        }

class ManagedObject:
    function __init__(object_id, object_type, initial_data, manager):
        self.id = object_id
        self.object_type = object_type
        self.data = initial_data or {}
        self.manager = manager
        self.created_at = get_current_timestamp()
        self.last_updated = self.created_at
        self.version = 1
    
    function update(updates):
        return self.manager.update_object(self.id, updates)
    
    function delete():
        return self.manager.delete_object(self.id)
    
    function to_dict():
        return {
            "id": self.id,
            "object_type": self.object_type,
            "data": self.data,
            "created_at": self.created_at,
            "last_updated": self.last_updated,
            "version": self.version
        }

think "Let's create a comprehensive object management system"

manager = LifecycleManager()

think "Add lifecycle hooks for auditing"
manager.add_lifecycle_hook("after_create", function(obj):
    show "📝 AUDIT: Created " + obj.object_type + " with ID " + str(obj.id)
)

manager.add_lifecycle_hook("before_update", function(obj, updates):
    show "📝 AUDIT: About to update " + obj.object_type + " " + str(obj.id)
    show "    Updates: " + str(updates)
)

manager.add_lifecycle_hook("after_update", function(obj, old_data, updates):
    show "📝 AUDIT: Updated " + obj.object_type + " " + str(obj.id)
    obj.version += 1
    show "    Version: " + str(obj.version)
)

manager.add_lifecycle_hook("before_delete", function(obj):
    show "📝 AUDIT: About to delete " + obj.object_type + " " + str(obj.id)
)

think "Add validation hooks"
manager.add_lifecycle_hook("before_create", function(obj):
    when obj.object_type == "user" and not obj.data.get("email"):
        raise ValueError("User must have an email address")
)

manager.add_lifecycle_hook("before_update", function(obj, updates):
    when obj.object_type == "user" and "email" in updates:
        email = updates["email"]
        when "@" not in email:
            raise ValueError("Invalid email format")
)

think "Test the lifecycle management system"
try:
    think "Create user objects"
    user1 = manager.create_object("user", {
        "name": "Alice Smith",
        "email": "alice@example.com",
        "age": 28
    })
    
    user2 = manager.create_object("user", {
        "name": "Bob Johnson",
        "email": "bob@example.com",
        "age": 35
    })
    
    think "Create product objects"
    product1 = manager.create_object("product", {
        "name": "Laptop",
        "price": 999.99,
        "category": "electronics"
    })
    
    think "Update objects"
    user1.update({"age": 29})
    product1.update({"price": 899.99})
    
    think "Show statistics"
    stats = manager.get_stats()
    show "📊 Object statistics:"
    show "  Total objects: " + str(stats["total_objects"])
    show "  Object types: " + str(stats["object_types"])
    
    think "List all objects"
    show "📋 All objects:"
    for obj in manager.get_all_objects():
        show "  " + obj.object_type + " " + str(obj.id) + ": " + str(obj.data)
    
    think "Delete an object"
    manager.delete_object(user2.id)
    
    think "Try to create invalid user (should fail)"
    try:
        invalid_user = manager.create_object("user", {"name": "No Email User"})
    except error:
        show "✅ Validation correctly prevented invalid user creation: " + str(error)
    
    think "Try to update with invalid email (should fail)"
    try:
        user1.update({"email": "invalid-email"})
    except error:
        show "✅ Validation correctly prevented invalid email update: " + str(error)

except error:
    show "❌ Error in lifecycle management: " + str(error)

show "🎯 Final object count: " + str(manager.get_stats()["total_objects"])
```

### 💡 Learning Checkpoint 1
**🎯 What did we learn?**
- How to create sophisticated property systems with validation
- How to implement dynamic object modification at runtime
- How to build comprehensive object lifecycle management
- How to use hooks and callbacks for extensible systems
- How to create flexible, maintainable object architectures

### 🔄 Progress Update
```
Chapter 10 Progress: [██░░░░░░░░] 20% Complete
├── ✅ Advanced Object System (3/3 sections) - COMPLETE!
├── 💾 Memory Management (0/3 sections)
├── 🛡️ Error Handling Patterns (0/3 sections)
├── 🎨 Metaprogramming (0/3 sections)
├── ⚡ Performance Optimization (0/3 sections)
└── 🏆 Real-World Application (0/1 project)
```

---

## Section 2: Memory Management and Performance

### Understanding Sona's Memory Model

Sona uses a sophisticated memory management system that combines automatic garbage collection with manual control when needed:

```sona
// Memory-aware programming patterns
class MemoryEfficientDataProcessor {
    _buffer_pool: []
    _max_buffer_size: 0
    _stats: {}

    constructor(max_buffer_size = 1024 * 1024) {  // 1MB default
        self._buffer_pool = []
        self._max_buffer_size = max_buffer_size
        self._stats = {
            buffers_created: 0,
            buffers_reused: 0,
            peak_memory_usage: 0,
            current_memory_usage: 0
        }
    }

    // Get a buffer from the pool or create a new one
    get_buffer(size) {
        // Check if we have a suitable buffer in the pool
        for i in range(len(self._buffer_pool)) {
            buffer = self._buffer_pool[i]
            if buffer.capacity >= size and buffer.capacity <= size * 2 {
                // Reuse this buffer
                self._buffer_pool.remove(i)
                buffer.clear()
                self._stats.buffers_reused += 1
                return buffer
            }
        }

        // Create new buffer
        if size > self._max_buffer_size {
            throw MemoryError("Requested buffer size exceeds maximum: " + str(size))
        }

        buffer = Buffer(size)
        self._stats.buffers_created += 1
        self._stats.current_memory_usage += size

        if self._stats.current_memory_usage > self._stats.peak_memory_usage {
            self._stats.peak_memory_usage = self._stats.current_memory_usage
        }

        return buffer
    }

    // Return a buffer to the pool
    return_buffer(buffer) {
        if len(self._buffer_pool) < 10 {  // Keep max 10 buffers in pool
            self._buffer_pool.append(buffer)
        } else {
            // Release the buffer
            buffer.release()
            self._stats.current_memory_usage -= buffer.capacity
        }
    }

    // Process large datasets efficiently
    process_large_dataset(data_source, chunk_size = 1024) {
        results = []
        buffer = self.get_buffer(chunk_size)

        try {
            while data_source.has_more() {
                // Read chunk into buffer
                bytes_read = data_source.read_into(buffer, chunk_size)

                // Process the chunk
                processed_chunk = self.process_chunk(buffer, bytes_read)
                results.append(processed_chunk)

                // Clear buffer for next iteration
                buffer.clear()

                // Optional: Force garbage collection periodically
                if len(results) % 100 == 0 {
                    force_gc()
                    print("Processed " + str(len(results)) + " chunks, memory usage: " + str(get_memory_usage()) + " MB")
                }
            }
        } finally {
            // Always return the buffer to the pool
            self.return_buffer(buffer)
        }

        return results
    }

    process_chunk(buffer, size) {
        // Process the data in the buffer
        processed_data = []

        for i in range(size) {
            byte_value = buffer.get_byte(i)
            // Example processing: convert to uppercase if it's a letter
            if byte_value >= 97 and byte_value <= 122 {  // lowercase letter
                processed_data.append(byte_value - 32)
            } else {
                processed_data.append(byte_value)
            }
        }

        return processed_data
    }

    get_memory_stats() {
        return {
            buffers_created: self._stats.buffers_created,
            buffers_reused: self._stats.buffers_reused,
            reuse_ratio: self._stats.buffers_reused / max(1, self._stats.buffers_created + self._stats.buffers_reused),
            peak_memory_mb: self._stats.peak_memory_usage / (1024 * 1024),
            current_memory_mb: self._stats.current_memory_usage / (1024 * 1024),
            pool_size: len(self._buffer_pool)
        }
    }
}

// Usage example
processor = MemoryEfficientDataProcessor(2 * 1024 * 1024)  // 2MB max buffer

// Simulate processing a large file
file_data = FileDataSource("large_dataset.bin")
results = processor.process_large_dataset(file_data, 4096)  // 4KB chunks

print("Processing complete!")
print("Memory statistics:", processor.get_memory_stats())
```

### Custom Memory Allocators

For performance-critical applications, you can implement custom allocation strategies:

```sona
// Custom allocator for specific use cases
class PoolAllocator {
    _pool: []
    _free_objects: []
    _object_factory: null
    _pool_size: 0

    constructor(object_factory, initial_size = 100) {
        self._pool = []
        self._free_objects = []
        self._object_factory = object_factory
        self._pool_size = initial_size

        // Pre-allocate objects
        for i in range(initial_size) {
            obj = self._object_factory()
            obj._pool_index = i
            self._pool.append(obj)
            self._free_objects.append(obj)
        }

        print("Pool allocator initialized with " + str(initial_size) + " objects")
    }

    // Get an object from the pool
    acquire() {
        if len(self._free_objects) == 0 {
            // Expand the pool if needed
            self.expand_pool(self._pool_size / 2)
        }

        obj = self._free_objects.pop()
        obj.reset()  // Reset object state for reuse
        return obj
    }

    // Return an object to the pool
    release(obj) {
        if obj._pool_index >= 0 and obj._pool_index < len(self._pool) {
            self._free_objects.append(obj)
        } else {
            throw PoolError("Object does not belong to this pool")
        }
    }

    // Expand the pool dynamically
    expand_pool(additional_size) {
        old_size = len(self._pool)

        for i in range(additional_size) {
            obj = self._object_factory()
            obj._pool_index = old_size + i
            self._pool.append(obj)
            self._free_objects.append(obj)
        }

        print("Pool expanded by " + str(additional_size) + " objects, total: " + str(len(self._pool)))
    }

    get_stats() {
        return {
            total_objects: len(self._pool),
            free_objects: len(self._free_objects),
            used_objects: len(self._pool) - len(self._free_objects),
            utilization: (len(self._pool) - len(self._free_objects)) / len(self._pool)
        }
    }
}

// Example: Pool for game entities
class GameEntity {
    x: 0
    y: 0
    health: 100
    active: false
    _pool_index: -1

    constructor() {
        self.reset()
    }

    reset() {
        self.x = 0
        self.y = 0
        self.health = 100
        self.active = false
    }

    update(delta_time) {
        if self.active {
            // Game entity update logic
            self.x += 1  // Simple movement
        }
    }
}

// Create entity pool
entity_pool = PoolAllocator(func() { return GameEntity() }, 1000)

// Game loop simulation
active_entities = []

for frame in range(100) {
    // Spawn some entities
    if frame % 10 == 0 {
        for i in range(5) {
            entity = entity_pool.acquire()
            entity.active = true
            entity.x = random() * 800
            entity.y = random() * 600
            active_entities.append(entity)
        }
    }

    // Update entities
    for entity in active_entities {
        entity.update(0.016)  // 60 FPS

        // Remove entities that are off-screen
        if entity.x > 1000 {
            entity.active = false
            entity_pool.release(entity)
            active_entities.remove(entity)
        }
    }

    // Print stats occasionally
    if frame % 25 == 0 {
        stats = entity_pool.get_stats()
        print("Frame " + str(frame) + " - Pool utilization: " + str(int(stats.utilization * 100)) + "%")
    }
}
```

---

## 🛡️ Error Handling Patterns: Building Resilient Applications

### 🎯 Section Goal
Master advanced error handling patterns to build applications that gracefully handle unexpected situations and recover from failures.

### 🔄 Circuit Breaker Pattern and Retry Strategies

```sona
think "Circuit breakers prevent cascading failures in distributed systems"

class CircuitBreaker:
    function __init__(failure_threshold, recovery_timeout, max_retries):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.max_retries = max_retries
        self.failure_count = 0
        self.last_failure_time = None
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
        self.success_count = 0
        self.total_calls = 0
        self.total_failures = 0
    
    function call(operation, *args, **kwargs):
        self.total_calls += 1
        
        think "Check circuit breaker state"
        when self.state == "OPEN":
            when self.should_attempt_reset():
                self.state = "HALF_OPEN"
                show "🔄 Circuit breaker moved to HALF_OPEN state"
            else:
                self.total_failures += 1
                show "⚡ Circuit breaker is OPEN, failing fast"
                raise CircuitBreakerError("Circuit breaker is open")
        
        think "Attempt the operation"
        try:
            result = operation(*args, **kwargs)
            self.on_success()
            return result
        except error as e:
            self.on_failure(e)
            raise e
    
    function on_success():
        self.success_count += 1
        
        when self.state == "HALF_OPEN":
            self.reset()
            show "✅ Circuit breaker reset to CLOSED state"
        elif self.state == "CLOSED":
            think "Reset failure count on successful operation"
            self.failure_count = 0
    
    function on_failure(error):
        self.failure_count += 1
        self.total_failures += 1
        self.last_failure_time = get_current_timestamp()
        
        show "❌ Operation failed: " + str(error)
        show "   Failure count: " + str(self.failure_count) + "/" + str(self.failure_threshold)
        
        when self.failure_count >= self.failure_threshold:
            self.state = "OPEN"
            show "⚡ Circuit breaker opened due to failures"
    
    function should_attempt_reset():
        when self.last_failure_time is None:
            return False
        
        current_time = get_current_timestamp()
        time_since_failure = current_time - self.last_failure_time
        return time_since_failure >= self.recovery_timeout
    
    function reset():
        self.state = "CLOSED"
        self.failure_count = 0
        self.success_count = 0
        self.last_failure_time = None
    
    function get_stats():
        return {
            "state": self.state,
            "failure_count": self.failure_count,
            "success_count": self.success_count,
            "total_calls": self.total_calls,
            "total_failures": self.total_failures,
            "success_rate": (self.total_calls - self.total_failures) / max(1, self.total_calls) * 100
        }

class RetryStrategy:
    function __init__(max_attempts, base_delay, max_delay, backoff_multiplier):
        self.max_attempts = max_attempts
        self.base_delay = base_delay
        self.max_delay = max_delay
        self.backoff_multiplier = backoff_multiplier
    
    function execute(operation, *args, **kwargs):
        last_exception = None
        
        for attempt in range(self.max_attempts):
            try:
                show "🔄 Attempt " + str(attempt + 1) + "/" + str(self.max_attempts)
                result = operation(*args, **kwargs)
                
                when attempt > 0:
                    show "✅ Operation succeeded after " + str(attempt + 1) + " attempts"
                
                return result
            
            except error as e:
                last_exception = e
                
                when attempt < self.max_attempts - 1:
                    delay = self.calculate_delay(attempt)
                    show "⏳ Attempt " + str(attempt + 1) + " failed, retrying in " + str(delay) + "s"
                    show "   Error: " + str(e)
                    time.sleep(delay)
                else:
                    show "❌ All " + str(self.max_attempts) + " attempts failed"
        
        think "All attempts failed, raise the last exception"
        raise last_exception
    
    function calculate_delay(attempt):
        delay = self.base_delay * (self.backoff_multiplier ** attempt)
        return min(delay, self.max_delay)

class CircuitBreakerError(Exception):
    pass

think "Let's create a resilient service with circuit breaker and retry logic"

class ExternalService:
    function __init__(name, failure_rate):
        self.name = name
        self.failure_rate = failure_rate
        self.call_count = 0
    
    function call_api(data):
        self.call_count += 1
        
        think "Simulate network call with potential failure"
        import random
        
        when random.random() < self.failure_rate:
            show "🌐 " + self.name + " API call failed (simulated)"
            raise ServiceError("Network timeout from " + self.name)
        
        show "🌐 " + self.name + " API call succeeded"
        return {"status": "success", "data": data, "call_count": self.call_count}

class ServiceError(Exception):
    pass

think "Create external service with 70% failure rate"
unreliable_service = ExternalService("PaymentAPI", 0.7)

think "Set up circuit breaker and retry strategy"
circuit_breaker = CircuitBreaker(
    failure_threshold=3,
    recovery_timeout=5.0,
    max_retries=3
)

retry_strategy = RetryStrategy(
    max_attempts=3,
    base_delay=1.0,
    max_delay=5.0,
    backoff_multiplier=2.0
)

think "Create a resilient operation combining circuit breaker and retry"
function resilient_api_call(data):
    return circuit_breaker.call(
        function(): 
            return retry_strategy.execute(
                unreliable_service.call_api,
                data
            )
    )

think "Test the resilient system"
show "🧪 Testing resilient service calls..."

for i in range(15):
    try:
        result = resilient_api_call({"transaction_id": i})
        show "✅ Call " + str(i + 1) + " succeeded: " + str(result)
        
    except CircuitBreakerError as e:
        show "⚡ Call " + str(i + 1) + " failed due to circuit breaker: " + str(e)
        
    except ServiceError as e:
        show "❌ Call " + str(i + 1) + " failed: " + str(e)
    
    except Exception as e:
        show "💥 Call " + str(i + 1) + " failed with unexpected error: " + str(e)
    
    think "Small delay between calls"
    time.sleep(0.5)

think "Show final circuit breaker statistics"
stats = circuit_breaker.get_stats()
show "📊 Circuit Breaker Final Statistics:"
show "  State: " + stats["state"]
show "  Total calls: " + str(stats["total_calls"])
show "  Total failures: " + str(stats["total_failures"])
show "  Success rate: " + str(round(stats["success_rate"], 2)) + "%"
show "  Current failure count: " + str(stats["failure_count"])
```

### 🎨 Exception Hierarchies and Custom Error Types

```sona
think "Well-designed exception hierarchies improve error handling"

class SonaException(Exception):
    function __init__(message, error_code, context, recovery_suggestion):
        super().__init__(message)
        self.error_code = error_code
        self.context = context or {}
        self.recovery_suggestion = recovery_suggestion
        self.timestamp = get_current_timestamp()
        self.stack_trace = get_stack_trace()
    
    function to_dict():
        return {
            "message": str(self),
            "error_code": self.error_code,
            "context": self.context,
            "recovery_suggestion": self.recovery_suggestion,
            "timestamp": self.timestamp,
            "stack_trace": self.stack_trace
        }
    
    function log_error(logger):
        logger.error(self.to_dict())

class ValidationError(SonaException):
    function __init__(message, field_name, invalid_value, valid_options):
        super().__init__(
            message,
            error_code="VALIDATION_ERROR",
            context={
                "field_name": field_name,
                "invalid_value": invalid_value,
                "valid_options": valid_options
            },
            recovery_suggestion="Please provide a valid value for " + field_name
        )

class BusinessLogicError(SonaException):
    function __init__(message, business_rule, current_state):
        super().__init__(
            message,
            error_code="BUSINESS_LOGIC_ERROR",
            context={
                "business_rule": business_rule,
                "current_state": current_state
            },
            recovery_suggestion="Please check business requirements and try again"
        )

class ResourceError(SonaException):
    function __init__(message, resource_type, resource_id, action):
        super().__init__(
            message,
            error_code="RESOURCE_ERROR",
            context={
                "resource_type": resource_type,
                "resource_id": resource_id,
                "action": action
            },
            recovery_suggestion="Please verify resource availability and permissions"
        )

class ConfigurationError(SonaException):
    function __init__(message, config_key, config_value, expected_type):
        super().__init__(
            message,
            error_code="CONFIGURATION_ERROR",
            context={
                "config_key": config_key,
                "config_value": config_value,
                "expected_type": expected_type
            },
            recovery_suggestion="Please check configuration file and correct the value"
        )

class ErrorHandler:
    function __init__(logger):
        self.logger = logger
        self.error_counts = {}
        self.error_handlers = {}
    
    function register_handler(error_type, handler_function):
        self.error_handlers[error_type] = handler_function
        show "📝 Registered handler for " + error_type.__name__
    
    function handle_error(error):
        error_type = type(error)
        
        think "Update error statistics"
        error_name = error_type.__name__
        self.error_counts[error_name] = self.error_counts.get(error_name, 0) + 1
        
        think "Log the error"
        when hasattr(error, 'log_error'):
            error.log_error(self.logger)
        else:
            self.logger.error("Unhandled error: " + str(error))
        
        think "Execute specific handler if available"
        when error_type in self.error_handlers:
            try:
                result = self.error_handlers[error_type](error)
                show "✅ Error handled successfully by custom handler"
                return result
            except Exception as handler_error:
                show "💥 Error handler failed: " + str(handler_error)
        
        think "Fall back to generic error handling"
        return self.generic_error_handler(error)
    
    function generic_error_handler(error):
        show "🔧 Generic error handler processing: " + str(error)
        
        when isinstance(error, SonaException):
            show "💡 Recovery suggestion: " + error.recovery_suggestion
            return {"handled": True, "recovery_suggestion": error.recovery_suggestion}
        
        return {"handled": False, "error": str(error)}
    
    function get_error_statistics():
        return {
            "total_errors": sum(self.error_counts.values()),
            "error_counts": self.error_counts,
            "registered_handlers": len(self.error_handlers)
        }

think "Let's create a comprehensive error handling system"

class SimpleLogger:
    function error(message):
        show "🚨 LOG ERROR: " + str(message)
    
    function info(message):
        show "ℹ️ LOG INFO: " + str(message)

logger = SimpleLogger()
error_handler = ErrorHandler(logger)

think "Register specific error handlers"
error_handler.register_handler(ValidationError, function(error):
    show "🔍 Validation error handler called"
    show "   Field: " + error.context["field_name"]
    show "   Invalid value: " + str(error.context["invalid_value"])
    show "   Valid options: " + str(error.context["valid_options"])
    return {"handled": True, "field_corrected": True}
)

error_handler.register_handler(BusinessLogicError, function(error):
    show "📋 Business logic error handler called"
    show "   Rule: " + error.context["business_rule"]
    show "   Current state: " + str(error.context["current_state"])
    return {"handled": True, "business_rule_applied": True}
)

error_handler.register_handler(ResourceError, function(error):
    show "📁 Resource error handler called"
    show "   Resource type: " + error.context["resource_type"]
    show "   Resource ID: " + str(error.context["resource_id"])
    show "   Action: " + error.context["action"]
    return {"handled": True, "resource_fallback_used": True}
)

think "Test the error handling system"
show "🧪 Testing comprehensive error handling..."

think "Test 1: Validation error"
try:
    raise ValidationError(
        "Invalid email format",
        field_name="email",
        invalid_value="not-an-email",
        valid_options=["valid email format with @ symbol"]
    )
except Exception as e:
    result = error_handler.handle_error(e)
    show "Result: " + str(result)

think "Test 2: Business logic error"
try:
    raise BusinessLogicError(
        "Cannot withdraw more than account balance",
        business_rule="withdrawal_limit_check",
        current_state={"balance": 100, "withdrawal_amount": 500}
    )
except Exception as e:
    result = error_handler.handle_error(e)
    show "Result: " + str(result)

think "Test 3: Resource error"
try:
    raise ResourceError(
        "File not found",
        resource_type="file",
        resource_id="config.json",
        action="read"
    )
except Exception as e:
    result = error_handler.handle_error(e)
    show "Result: " + str(result)

think "Test 4: Configuration error"
try:
    raise ConfigurationError(
        "Invalid port number",
        config_key="server.port",
        config_value="not-a-number",
        expected_type="integer"
    )
except Exception as e:
    result = error_handler.handle_error(e)
    show "Result: " + str(result)

think "Test 5: Generic Python exception"
try:
    raise ValueError("This is a standard Python exception")
except Exception as e:
    result = error_handler.handle_error(e)
    show "Result: " + str(result)

think "Show error statistics"
stats = error_handler.get_error_statistics()
show "📊 Error Handler Statistics:"
show "  Total errors handled: " + str(stats["total_errors"])
show "  Registered handlers: " + str(stats["registered_handlers"])
show "  Error counts by type:"
for error_type, count in stats["error_counts"].items():
    show "    " + error_type + ": " + str(count)
```

### 🔄 Error Recovery and Fallback Systems

```sona
think "Implement sophisticated error recovery mechanisms"

class FallbackChain:
    function __init__(name):
        self.name = name
        self.fallback_strategies = []
        self.execution_history = []
    
    function add_fallback(strategy_function, description, condition_function):
        self.fallback_strategies.append({
            "strategy": strategy_function,
            "description": description,
            "condition": condition_function or (function(): return True)
        })
        show "🔗 Added fallback strategy: " + description
    
    function execute(primary_operation, *args, **kwargs):
        think "Try primary operation first"
        try:
            show "🎯 Executing primary operation for " + self.name
            result = primary_operation(*args, **kwargs)
            
            self.execution_history.append({
                "type": "primary",
                "success": True,
                "result": result,
                "timestamp": get_current_timestamp()
            })
            
            return result
            
        except Exception as primary_error:
            show "❌ Primary operation failed: " + str(primary_error)
            
            self.execution_history.append({
                "type": "primary",
                "success": False,
                "error": str(primary_error),
                "timestamp": get_current_timestamp()
            })
            
            think "Try fallback strategies"
            return self.execute_fallbacks(primary_error, *args, **kwargs)
    
    function execute_fallbacks(primary_error, *args, **kwargs):
        for i, fallback in enumerate(self.fallback_strategies):
            try:
                think "Check if fallback condition is met"
                when not fallback["condition"]():
                    show "⏭️ Skipping fallback " + str(i + 1) + " (condition not met)"
                    continue
                
                show "🔄 Trying fallback " + str(i + 1) + ": " + fallback["description"]
                result = fallback["strategy"](*args, **kwargs)
                
                self.execution_history.append({
                    "type": "fallback",
                    "strategy_index": i,
                    "description": fallback["description"],
                    "success": True,
                    "result": result,
                    "timestamp": get_current_timestamp()
                })
                
                show "✅ Fallback " + str(i + 1) + " succeeded"
                return result
                
            except Exception as fallback_error:
                show "❌ Fallback " + str(i + 1) + " failed: " + str(fallback_error)
                
                self.execution_history.append({
                    "type": "fallback",
                    "strategy_index": i,
                    "description": fallback["description"],
                    "success": False,
                    "error": str(fallback_error),
                    "timestamp": get_current_timestamp()
                })
        
        think "All fallbacks failed, raise the original error"
        show "💥 All fallback strategies failed, raising original error"
        raise primary_error
    
    function get_execution_history():
        return self.execution_history
    
    function get_success_rate():
        total_executions = len(self.execution_history)
        when total_executions == 0:
            return 0
        
        successful_executions = sum(1 for entry in self.execution_history if entry["success"])
        return (successful_executions / total_executions) * 100

class ErrorRecoverySystem:
    function __init__():
        self.recovery_strategies = {}
        self.recovery_history = []
    
    function register_recovery_strategy(error_type, strategy_function):
        self.recovery_strategies[error_type] = strategy_function
        show "📝 Registered recovery strategy for " + error_type.__name__
    
    function attempt_recovery(error, context):
        error_type = type(error)
        
        when error_type in self.recovery_strategies:
            try:
                show "🔧 Attempting recovery for " + error_type.__name__
                recovery_result = self.recovery_strategies[error_type](error, context)
                
                self.recovery_history.append({
                    "error_type": error_type.__name__,
                    "success": True,
                    "recovery_result": recovery_result,
                    "timestamp": get_current_timestamp()
                })
                
                show "✅ Recovery succeeded: " + str(recovery_result)
                return recovery_result
                
            except Exception as recovery_error:
                show "❌ Recovery failed: " + str(recovery_error)
                
                self.recovery_history.append({
                    "error_type": error_type.__name__,
                    "success": False,
                    "recovery_error": str(recovery_error),
                    "timestamp": get_current_timestamp()
                })
                
                return None
        else:
            show "⚠️ No recovery strategy registered for " + error_type.__name__
            return None
    
    function get_recovery_stats():
        total_attempts = len(self.recovery_history)
        successful_recoveries = sum(1 for entry in self.recovery_history if entry["success"])
        
        return {
            "total_attempts": total_attempts,
            "successful_recoveries": successful_recoveries,
            "success_rate": (successful_recoveries / max(1, total_attempts)) * 100
        }

think "Let's create a comprehensive error recovery system"

class DatabaseConnection:
    function __init__(name, failure_rate):
        self.name = name
        self.failure_rate = failure_rate
        self.connection_count = 0
        self.is_connected = False
    
    function connect():
        self.connection_count += 1
        
        import random
        when random.random() < self.failure_rate:
            raise ConnectionError("Failed to connect to " + self.name)
        
        self.is_connected = True
        show "🔌 Connected to " + self.name
        return {"connected": True, "connection_id": self.connection_count}
    
    function query(sql):
        when not self.is_connected:
            raise ConnectionError("Not connected to " + self.name)
        
        show "📊 Executing query: " + sql
        return {"result": "Query executed successfully", "rows": 5}

think "Create database connections with different reliability"
primary_db = DatabaseConnection("PrimaryDB", 0.6)
secondary_db = DatabaseConnection("SecondaryDB", 0.3)
cache_db = DatabaseConnection("CacheDB", 0.1)

think "Set up fallback chain for database operations"
db_fallback = FallbackChain("DatabaseQuery")

think "Add fallback strategies"
db_fallback.add_fallback(
    function(sql): return secondary_db.connect() and secondary_db.query(sql),
    "Secondary database fallback",
    function(): return True
)

db_fallback.add_fallback(
    function(sql): return cache_db.connect() and cache_db.query(sql),
    "Cache database fallback",
    function(): return True
)

db_fallback.add_fallback(
    function(sql): return {"result": "Cached result", "rows": 0, "source": "cache"},
    "Static cache fallback",
    function(): return True
)

think "Set up error recovery system"
recovery_system = ErrorRecoverySystem()

recovery_system.register_recovery_strategy(ConnectionError, function(error, context):
    show "🔄 Attempting to recover from connection error"
    show "   Error: " + str(error)
    show "   Context: " + str(context)
    
    think "Try to reconnect"
    try:
        context["connection"].connect()
        return {"recovered": True, "action": "reconnected"}
    except:
        return {"recovered": False, "action": "reconnection_failed"}
)

think "Create a resilient database operation"
function resilient_database_query(sql):
    def primary_operation(sql):
        connection_result = primary_db.connect()
        return primary_db.query(sql)
    
    try:
        return db_fallback.execute(primary_operation, sql)
    except Exception as e:
        think "Try error recovery"
        recovery_result = recovery_system.attempt_recovery(e, {"connection": primary_db})
        
        when recovery_result and recovery_result["recovered"]:
            show "🔄 Recovery succeeded, retrying operation"
            return primary_operation(sql)
        else:
            show "💥 Recovery failed, operation unsuccessful"
            raise e

think "Test the resilient system"
show "🧪 Testing resilient database operations..."

for i in range(10):
    try:
        result = resilient_database_query("SELECT * FROM users WHERE id = " + str(i))
        show "✅ Query " + str(i + 1) + " succeeded: " + str(result["result"])
        
    except Exception as e:
        show "❌ Query " + str(i + 1) + " failed: " + str(e)
    
    show "---"

think "Show execution statistics"
show "📊 Fallback Chain Execution History:"
for entry in db_fallback.get_execution_history():
    show "  " + entry["type"] + ": " + str(entry["success"]) + " - " + str(entry.get("description", "primary"))

show "📈 Fallback Success Rate: " + str(round(db_fallback.get_success_rate(), 2)) + "%"

show "📊 Recovery System Statistics:"
recovery_stats = recovery_system.get_recovery_stats()
show "  Total recovery attempts: " + str(recovery_stats["total_attempts"])
show "  Successful recoveries: " + str(recovery_stats["successful_recoveries"])
show "  Recovery success rate: " + str(round(recovery_stats["success_rate"], 2)) + "%"

function get_current_timestamp():
    import time
    return time.time()

function get_stack_trace():
    import traceback
    return traceback.format_exc()
```

### 💡 Learning Checkpoint 3
**🎯 What did we learn?**
- How to implement circuit breaker patterns to prevent cascading failures
- How to create retry strategies with exponential backoff
- How to build comprehensive exception hierarchies
- How to implement fallback chains for resilient operations
- How to create error recovery systems that can handle complex failure scenarios

### 🔄 Progress Update
```
Chapter 10 Progress: [██████░░░░] 60% Complete
├── ✅ Advanced Object System (3/3 sections) - COMPLETE!
├── ✅ Memory Management (3/3 sections) - COMPLETE!
├── ✅ Error Handling Patterns (3/3 sections) - COMPLETE!
├── 🎨 Metaprogramming (0/3 sections)
├── ⚡ Performance Optimization (0/3 sections)
└── 🏆 Real-World Application (0/1 project)
```

---

## 🎨 Metaprogramming and Code Generation

### 🎯 Section Goal
Master metaprogramming techniques to create flexible, maintainable code that writes itself and adapts to changing requirements.

### 💻 Dynamic Code Generation and AST Manipulation

```sona
think "Code generation allows us to create programs that write other programs"

class CodeGenerator:
    function __init__(language_target):
        self.language_target = language_target
        self.generated_code = []
        self.indentation_level = 0
        self.imports = []
        self.classes = []
        self.functions = []
    
    function set_indentation(level):
        self.indentation_level = level
    
    function add_line(code_line):
        indent = "    " * self.indentation_level
        self.generated_code.append(indent + code_line)
        show "📝 Added line: " + indent + code_line
    
    function add_import(import_statement):
        when import_statement not in self.imports:
            self.imports.append(import_statement)
            show "📦 Added import: " + import_statement
    
    function start_class(class_name, base_class):
        self.add_line("class " + class_name + "(" + base_class + "):")
        self.indentation_level += 1
        self.classes.append(class_name)
        show "🏗️ Started class: " + class_name
    
    function end_class():
        self.indentation_level -= 1
        self.add_line("")
        show "✅ Ended class"
    
    function add_method(method_name, parameters, body_lines):
        self.add_line("function " + method_name + "(" + ", ".join(parameters) + "):")
        self.indentation_level += 1
        
        for line in body_lines:
            self.add_line(line)
        
        self.indentation_level -= 1
        self.add_line("")
        show "🔧 Added method: " + method_name
    
    function add_property(property_name, property_type, default_value):
        self.add_line("self." + property_name + " = " + str(default_value) + "  # " + property_type)
        show "📝 Added property: " + property_name
    
    function generate_crud_class(entity_name, fields):
        think "Generate a complete CRUD class for an entity"
        
        class_name = entity_name + "Manager"
        self.start_class(class_name, "object")
        
        think "Add constructor"
        constructor_body = ["self.data = []", "self.next_id = 1"]
        self.add_method("__init__", ["self"], constructor_body)
        
        think "Add create method"
        create_params = ["self"]
        create_body = ["entity = {"]
        create_body.append("    'id': self.next_id,")
        
        for field_name, field_type in fields.items():
            create_params.append(field_name)
            create_body.append("    '" + field_name + "': " + field_name + ",")
        
        create_body.append("}")
        create_body.append("self.data.append(entity)")
        create_body.append("self.next_id += 1")
        create_body.append("return entity")
        
        self.add_method("create", create_params, create_body)
        
        think "Add read method"
        read_body = [
            "for entity in self.data:",
            "    when entity['id'] == entity_id:",
            "        return entity",
            "return None"
        ]
        self.add_method("read", ["self", "entity_id"], read_body)
        
        think "Add update method"
        update_body = [
            "for entity in self.data:",
            "    when entity['id'] == entity_id:",
            "        entity.update(updates)",
            "        return entity",
            "return None"
        ]
        self.add_method("update", ["self", "entity_id", "updates"], update_body)
        
        think "Add delete method"
        delete_body = [
            "for i, entity in enumerate(self.data):",
            "    when entity['id'] == entity_id:",
            "        del self.data[i]",
            "        return True",
            "return False"
        ]
        self.add_method("delete", ["self", "entity_id"], delete_body)
        
        think "Add list method"
        list_body = ["return self.data.copy()"]
        self.add_method("list_all", ["self"], list_body)
        
        self.end_class()
        show "🎯 Generated CRUD class for " + entity_name
    
    function generate_validation_class(entity_name, field_validations):
        think "Generate validation class for an entity"
        
        class_name = entity_name + "Validator"
        self.start_class(class_name, "object")
        
        think "Add validate method"
        validate_body = ["errors = []"]
        
        for field_name, validation_rules in field_validations.items():
            validate_body.append("")
            validate_body.append("# Validate " + field_name)
            validate_body.append("when '" + field_name + "' in data:")
            validate_body.append("    value = data['" + field_name + "']")
            
            for rule in validation_rules:
                when rule["type"] == "required":
                    validate_body.append("    when value is None or value == '':")
                    validate_body.append("        errors.append('" + field_name + " is required')")
                
                elif rule["type"] == "min_length":
                    validate_body.append("    when len(str(value)) < " + str(rule["value"]) + ":")
                    validate_body.append("        errors.append('" + field_name + " must be at least " + str(rule["value"]) + " characters')")
                
                elif rule["type"] == "max_length":
                    validate_body.append("    when len(str(value)) > " + str(rule["value"]) + ":")
                    validate_body.append("        errors.append('" + field_name + " must be no more than " + str(rule["value"]) + " characters')")
                
                elif rule["type"] == "type_check":
                    validate_body.append("    when not isinstance(value, " + rule["value"] + "):")
                    validate_body.append("        errors.append('" + field_name + " must be a " + rule["value"] + "')")
        
        validate_body.append("")
        validate_body.append("return {")
        validate_body.append("    'is_valid': len(errors) == 0,")
        validate_body.append("    'errors': errors")
        validate_body.append("}")
        
        self.add_method("validate", ["self", "data"], validate_body)
        self.end_class()
        show "🔍 Generated validation class for " + entity_name
    
    function get_generated_code():
        think "Compile all generated code"
        full_code = []
        
        think "Add imports"
        for import_stmt in self.imports:
            full_code.append(import_stmt)
        
        when len(self.imports) > 0:
            full_code.append("")
        
        think "Add generated code"
        full_code.extend(self.generated_code)
        
        return "\n".join(full_code)
    
    function save_to_file(filename):
        code = self.get_generated_code()
        with open(filename, "w") as f:
            f.write(code)
        show "💾 Saved generated code to " + filename
    
    function execute_generated_code():
        think "Execute the generated code dynamically"
        code = self.get_generated_code()
        
        try:
            exec(code)
            show "✅ Generated code executed successfully"
        except Exception as e:
            show "❌ Error executing generated code: " + str(e)

think "Let's generate a complete application with CRUD operations"

generator = CodeGenerator("sona")

think "Define user entity"
user_fields = {
    "name": "str",
    "email": "str",
    "age": "int",
    "active": "bool"
}

user_validations = {
    "name": [
        {"type": "required"},
        {"type": "min_length", "value": 2},
        {"type": "max_length", "value": 100},
        {"type": "type_check", "value": "str"}
    ],
    "email": [
        {"type": "required"},
        {"type": "type_check", "value": "str"}
    ],
    "age": [
        {"type": "type_check", "value": "int"}
    ]
}

think "Generate user management system"
generator.generate_crud_class("User", user_fields)
generator.generate_validation_class("User", user_validations)

think "Define product entity"
product_fields = {
    "name": "str",
    "price": "float",
    "category": "str",
    "in_stock": "bool"
}

product_validations = {
    "name": [
        {"type": "required"},
        {"type": "min_length", "value": 1},
        {"type": "type_check", "value": "str"}
    ],
    "price": [
        {"type": "required"},
        {"type": "type_check", "value": "float"}
    ],
    "category": [
        {"type": "required"},
        {"type": "type_check", "value": "str"}
    ]
}

think "Generate product management system"
generator.generate_crud_class("Product", product_fields)
generator.generate_validation_class("Product", product_validations)

think "Show generated code"
generated_code = generator.get_generated_code()
show "🎨 Generated Code:"
show "=" * 50
show generated_code
show "=" * 50

think "Save the generated code"
generator.save_to_file("generated_managers.sona")

think "Execute the generated code to test it"
generator.execute_generated_code()

show "✅ Code generation completed successfully!"
```

### 🔌 API Builder and Domain-Specific Languages

```sona
think "Create a DSL for building REST APIs declaratively"

class APIBuilder:
    function __init__(name, version):
        self.name = name
        self.version = version
        self.endpoints = []
        self.middleware = []
        self.models = {}
        self.authentication = None
        self.cors_config = None
    
    function add_model(model_name, fields):
        self.models[model_name] = fields
        show "📊 Added model: " + model_name
    
    function add_endpoint(method, path, handler_config):
        endpoint = {
            "method": method.upper(),
            "path": path,
            "handler": handler_config.get("handler"),
            "middleware": handler_config.get("middleware", []),
            "authentication": handler_config.get("authentication", False),
            "validation": handler_config.get("validation"),
            "response_format": handler_config.get("response_format", "json")
        }
        self.endpoints.append(endpoint)
        show "🔗 Added endpoint: " + method.upper() + " " + path
    
    function add_middleware(middleware_name, config):
        self.middleware.append({
            "name": middleware_name,
            "config": config
        })
        show "🔧 Added middleware: " + middleware_name
    
    function set_authentication(auth_type, config):
        self.authentication = {
            "type": auth_type,
            "config": config
        }
        show "🔐 Set authentication: " + auth_type
    
    function set_cors(cors_config):
        self.cors_config = cors_config
        show "🌐 Set CORS configuration"
    
    function generate_api_code():
        think "Generate complete API code"
        
        code_lines = []
        
        think "Add imports"
        code_lines.append("from sona.web import WebServer, Route, Middleware")
        code_lines.append("from sona.auth import Authentication")
        code_lines.append("from sona.validation import Validator")
        code_lines.append("")
        
        think "Generate model classes"
        for model_name, fields in self.models.items():
            code_lines.append("class " + model_name + ":")
            code_lines.append("    function __init__(self):")
            
            for field_name, field_type in fields.items():
                default_value = self.get_default_value(field_type)
                code_lines.append("        self." + field_name + " = " + str(default_value))
            
            code_lines.append("")
        
        think "Generate API server class"
        code_lines.append("class " + self.name + "API:")
        code_lines.append("    function __init__(self):")
        code_lines.append("        self.server = WebServer()")
        code_lines.append("        self.setup_middleware()")
        code_lines.append("        self.setup_routes()")
        code_lines.append("")
        
        think "Generate middleware setup"
        code_lines.append("    function setup_middleware(self):")
        
        for middleware in self.middleware:
            config_str = str(middleware["config"]).replace("'", '"')
            code_lines.append("        self.server.add_middleware('" + middleware["name"] + "', " + config_str + ")")
        
        when self.cors_config:
            cors_str = str(self.cors_config).replace("'", '"')
            code_lines.append("        self.server.add_cors(" + cors_str + ")")
        
        code_lines.append("")
        
        think "Generate route setup"
        code_lines.append("    function setup_routes(self):")
        
        for endpoint in self.endpoints:
            route_config = {
                "method": endpoint["method"],
                "path": endpoint["path"],
                "handler": "self." + endpoint["handler"],
                "middleware": endpoint["middleware"],
                "authentication": endpoint["authentication"]
            }
            
            config_str = str(route_config).replace("'", '"')
            code_lines.append("        self.server.add_route(" + config_str + ")")
        
        code_lines.append("")
        
        think "Generate handler methods"
        for endpoint in self.endpoints:
            handler_name = endpoint["handler"]
            code_lines.append("    function " + handler_name + "(self, request):")
            code_lines.append("        # Handler for " + endpoint["method"] + " " + endpoint["path"])
            
            when endpoint["validation"]:
                code_lines.append("        validator = Validator()")
                code_lines.append("        validation_result = validator.validate(request.data, " + str(endpoint["validation"]) + ")")
                code_lines.append("        when not validation_result.is_valid:")
                code_lines.append("            return {'error': 'Validation failed', 'details': validation_result.errors}")
            
            code_lines.append("        # TODO: Implement handler logic")
            code_lines.append("        return {'status': 'success', 'method': '" + endpoint["method"] + "', 'path': '" + endpoint["path"] + "'}")
            code_lines.append("")
        
        think "Generate server startup"
        code_lines.append("    function start(self, host='localhost', port=8080):")
        code_lines.append("        show 'Starting " + self.name + " API server on ' + host + ':' + str(port)")
        code_lines.append("        self.server.start(host, port)")
        code_lines.append("")
        
        code_lines.append("# Initialize and start the API")
        code_lines.append("api = " + self.name + "API()")
        code_lines.append("api.start()")
        
        return "\n".join(code_lines)
    
    function get_default_value(field_type):
        defaults = {
            "str": "''",
            "int": "0",
            "float": "0.0",
            "bool": "False",
            "list": "[]",
            "dict": "{}"
        }
        return defaults.get(field_type, "None")
    
    function get_api_specification():
        think "Generate OpenAPI specification"
        
        spec = {
            "openapi": "3.0.0",
            "info": {
                "title": self.name,
                "version": self.version
            },
            "paths": {}
        }
        
        for endpoint in self.endpoints:
            path = endpoint["path"]
            method = endpoint["method"].lower()
            
            when path not in spec["paths"]:
                spec["paths"][path] = {}
            
            spec["paths"][path][method] = {
                "summary": "Handler for " + endpoint["method"] + " " + path,
                "parameters": [],
                "responses": {
                    "200": {
                        "description": "Success response",
                        "content": {
                            "application/json": {
                                "schema": {
                                    "type": "object"
                                }
                            }
                        }
                    }
                }
            }
        
        return spec

think "Let's build a complete REST API using our DSL"

api_builder = APIBuilder("UserManagement", "1.0.0")

think "Add data models"
api_builder.add_model("User", {
    "id": "int",
    "name": "str",
    "email": "str",
    "age": "int",
    "active": "bool"
})

api_builder.add_model("UserStats", {
    "total_users": "int",
    "active_users": "int",
    "average_age": "float"
})

think "Configure middleware"
api_builder.add_middleware("logging", {
    "level": "INFO",
    "format": "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
})

api_builder.add_middleware("rate_limiting", {
    "requests_per_minute": 100,
    "burst_size": 20
})

think "Set up authentication"
api_builder.set_authentication("jwt", {
    "secret": "your-secret-key",
    "algorithm": "HS256",
    "expiration": 3600
})

think "Configure CORS"
api_builder.set_cors({
    "allowed_origins": ["http://localhost:3000", "https://yourdomain.com"],
    "allowed_methods": ["GET", "POST", "PUT", "DELETE"],
    "allowed_headers": ["Content-Type", "Authorization"]
})

think "Add API endpoints"
api_builder.add_endpoint("GET", "/users", {
    "handler": "get_all_users",
    "authentication": True,
    "middleware": ["rate_limiting"]
})

api_builder.add_endpoint("GET", "/users/{id}", {
    "handler": "get_user_by_id",
    "authentication": True,
    "validation": {
        "id": [{"type": "integer", "min": 1}]
    }
})

api_builder.add_endpoint("POST", "/users", {
    "handler": "create_user",
    "authentication": True,
    "validation": {
        "name": [{"type": "string", "min_length": 2, "max_length": 100}],
        "email": [{"type": "string", "format": "email"}],
        "age": [{"type": "integer", "min": 18, "max": 120}]
    }
})

api_builder.add_endpoint("PUT", "/users/{id}", {
    "handler": "update_user",
    "authentication": True,
    "validation": {
        "id": [{"type": "integer", "min": 1}],
        "name": [{"type": "string", "min_length": 2, "max_length": 100}],
        "email": [{"type": "string", "format": "email"}],
        "age": [{"type": "integer", "min": 18, "max": 120}]
    }
})

api_builder.add_endpoint("DELETE", "/users/{id}", {
    "handler": "delete_user",
    "authentication": True,
    "validation": {
        "id": [{"type": "integer", "min": 1}]
    }
})

api_builder.add_endpoint("GET", "/users/stats", {
    "handler": "get_user_stats",
    "authentication": True,
    "middleware": ["rate_limiting"]
})

think "Generate the API code"
generated_api_code = api_builder.generate_api_code()
show "🎨 Generated API Code:"
show "=" * 60
show generated_api_code
show "=" * 60

think "Generate API specification"
api_spec = api_builder.get_api_specification()
show "📋 API Specification:"
show "=" * 40
import json
show json.dumps(api_spec, indent=2)
show "=" * 40

think "Save generated files"
with open("user_management_api.sona", "w") as f:
    f.write(generated_api_code)

with open("api_specification.json", "w") as f:
    json.dump(api_spec, f, indent=2)

show "✅ API generation completed!"
show "📁 Files created:"
show "  - user_management_api.sona"
show "  - api_specification.json"
```

### 🔍 Reflection and Dynamic Analysis

```sona
think "Reflection allows programs to examine and modify their own structure"

class ReflectionAnalyzer:
    function __init__(target_object):
        self.target_object = target_object
        self.analysis_history = []
        self.modifications = []
    
    function analyze_structure():
        think "Analyze the structure of the target object"
        
        analysis = {
            "object_type": type(self.target_object).__name__,
            "attributes": {},
            "methods": {},
            "inheritance": [],
            "memory_size": self.get_memory_size(),
            "timestamp": get_current_timestamp()
        }
        
        think "Analyze attributes"
        for attr_name in dir(self.target_object):
            when not attr_name.startswith("_"):
                attr_value = getattr(self.target_object, attr_name)
                analysis["attributes"][attr_name] = {
                    "type": type(attr_value).__name__,
                    "value": str(attr_value),
                    "is_callable": callable(attr_value),
                    "is_property": isinstance(attr_value, property)
                }
        
        think "Analyze methods"
        for method_name in dir(self.target_object):
            when not method_name.startswith("_"):
                method = getattr(self.target_object, method_name)
                when callable(method):
                    analysis["methods"][method_name] = {
                        "is_bound": hasattr(method, '__self__'),
                        "doc_string": getattr(method, '__doc__', None),
                        "parameters": self.get_method_parameters(method)
                    }
        
        think "Analyze inheritance"
        for base_class in type(self.target_object).__mro__:
            analysis["inheritance"].append(base_class.__name__)
        
        self.analysis_history.append(analysis)
        show "🔍 Analyzed object structure: " + analysis["object_type"]
        
        return analysis
    
    function get_method_parameters(method):
        think "Extract method parameter information"
        try:
            import inspect
            signature = inspect.signature(method)
            parameters = []
            
            for param_name, param in signature.parameters.items():
                param_info = {
                    "name": param_name,
                    "has_default": param.default != inspect.Parameter.empty,
                    "default_value": str(param.default) if param.default != inspect.Parameter.empty else None,
                    "annotation": str(param.annotation) if param.annotation != inspect.Parameter.empty else None
                }
                parameters.append(param_info)
            
            return parameters
        except Exception as e:
            return [{"error": str(e)}]
    
    function get_memory_size():
        think "Calculate approximate memory usage"
        import sys
        return sys.getsizeof(self.target_object)
    
    function modify_attribute(attr_name, new_value):
        think "Dynamically modify object attributes"
        
        when not hasattr(self.target_object, attr_name):
            raise AttributeError("Object does not have attribute: " + attr_name)
        
        old_value = getattr(self.target_object, attr_name)
        setattr(self.target_object, attr_name, new_value)
        
        modification = {
            "type": "attribute_modification",
            "attribute": attr_name,
            "old_value": old_value,
            "new_value": new_value,
            "timestamp": get_current_timestamp()
        }
        
        self.modifications.append(modification)
        show "🔧 Modified attribute " + attr_name + ": " + str(old_value) + " -> " + str(new_value)
        
        return modification
    
    function add_method(method_name, method_function):
        think "Dynamically add methods to objects"
        
        when hasattr(self.target_object, method_name):
            show "⚠️ Method " + method_name + " already exists, will be overwritten"
        
        setattr(self.target_object, method_name, method_function.__get__(self.target_object, type(self.target_object)))
        
        modification = {
            "type": "method_addition",
            "method": method_name,
            "timestamp": get_current_timestamp()
        }
        
        self.modifications.append(modification)
        show "➕ Added method: " + method_name
        
        return modification
    
    function remove_attribute(attr_name):
        think "Dynamically remove object attributes"
        
        when not hasattr(self.target_object, attr_name):
            raise AttributeError("Object does not have attribute: " + attr_name)
        
        old_value = getattr(self.target_object, attr_name)
        delattr(self.target_object, attr_name)
        
        modification = {
            "type": "attribute_removal",
            "attribute": attr_name,
            "old_value": old_value,
            "timestamp": get_current_timestamp()
        }
        
        self.modifications.append(modification)
        show "🗑️ Removed attribute: " + attr_name
        
        return modification
    
    function clone_object():
        think "Create a deep copy of the analyzed object"
        import copy
        
        try:
            cloned_object = copy.deepcopy(self.target_object)
            show "👥 Created clone of " + type(self.target_object).__name__
            return cloned_object
        except Exception as e:
            show "❌ Failed to clone object: " + str(e)
            return None
    
    function generate_class_definition():
        think "Generate class definition code based on analysis"
        
        analysis = self.analyze_structure()
        
        class_lines = []
        class_lines.append("class " + analysis["object_type"] + ":")
        
        think "Add attributes as class variables"
        for attr_name, attr_info in analysis["attributes"].items():
            when not attr_info["is_callable"]:
                class_lines.append("    " + attr_name + " = " + attr_info["value"])
        
        think "Add constructor"
        class_lines.append("")
        class_lines.append("    function __init__(self):")
        
        for attr_name, attr_info in analysis["attributes"].items():
            when not attr_info["is_callable"]:
                class_lines.append("        self." + attr_name + " = " + attr_info["value"])
        
        think "Add methods"
        for method_name, method_info in analysis["methods"].items():
            class_lines.append("")
            class_lines.append("    function " + method_name + "(self):")
            class_lines.append("        # Method implementation")
            class_lines.append("        pass")
        
        generated_code = "\n".join(class_lines)
        show "🎨 Generated class definition for " + analysis["object_type"]
        
        return generated_code
    
    function get_modification_history():
        return self.modifications
    
    function get_analysis_summary():
        when len(self.analysis_history) == 0:
            return {"error": "No analysis performed yet"}
        
        latest_analysis = self.analysis_history[-1]
        
        return {
            "object_type": latest_analysis["object_type"],
            "total_attributes": len(latest_analysis["attributes"]),
            "total_methods": len(latest_analysis["methods"]),
            "inheritance_depth": len(latest_analysis["inheritance"]),
            "memory_size": latest_analysis["memory_size"],
            "modifications_made": len(self.modifications),
            "analysis_count": len(self.analysis_history)
        }

class DynamicClassBuilder:
    function __init__(class_name):
        self.class_name = class_name
        self.attributes = {}
        self.methods = {}
        self.inheritance = []
        self.decorators = []
    
    function add_attribute(name, value, attribute_type):
        self.attributes[name] = {
            "value": value,
            "type": attribute_type,
            "timestamp": get_current_timestamp()
        }
        show "📝 Added attribute: " + name + " = " + str(value)
    
    function add_method(name, parameters, body, return_type):
        self.methods[name] = {
            "parameters": parameters,
            "body": body,
            "return_type": return_type,
            "timestamp": get_current_timestamp()
        }
        show "🔧 Added method: " + name + "(" + ", ".join(parameters) + ")"
    
    function add_inheritance(base_class):
        self.inheritance.append(base_class)
        show "🏗️ Added inheritance: " + str(base_class)
    
    function add_decorator(decorator_name, decorator_args):
        self.decorators.append({
            "name": decorator_name,
            "args": decorator_args
        })
        show "✨ Added decorator: @" + decorator_name
    
    function build_class():
        think "Dynamically create the class"
        
        class_dict = {}
        
        think "Add attributes to class dictionary"
        for attr_name, attr_info in self.attributes.items():
            class_dict[attr_name] = attr_info["value"]
        
        think "Add methods to class dictionary"
        for method_name, method_info in self.methods.items():
            method_code = self.generate_method_code(method_name, method_info)
            exec(method_code, globals(), class_dict)
        
        think "Create the class with inheritance"
        base_classes = tuple(self.inheritance) if self.inheritance else (object,)
        
        dynamic_class = type(self.class_name, base_classes, class_dict)
        
        show "🎯 Created dynamic class: " + self.class_name
        return dynamic_class
    
    function generate_method_code(method_name, method_info):
        think "Generate executable method code"
        
        code_lines = []
        
        think "Method definition"
        params = ["self"] + method_info["parameters"]
        code_lines.append("def " + method_name + "(" + ", ".join(params) + "):")
        
        think "Method body"
        for line in method_info["body"]:
            code_lines.append("    " + line)
        
        return "\n".join(code_lines)
    
    function generate_class_code():
        think "Generate complete class code as string"
        
        code_lines = []
        
        think "Add decorators"
        for decorator in self.decorators:
            code_lines.append("@" + decorator["name"])
        
        think "Class definition"
        if self.inheritance:
            inheritance_str = "(" + ", ".join([cls.__name__ for cls in self.inheritance]) + ")"
        else:
            inheritance_str = ""
        
        code_lines.append("class " + self.class_name + inheritance_str + ":")
        
        think "Add attributes"
        for attr_name, attr_info in self.attributes.items():
            code_lines.append("    " + attr_name + " = " + repr(attr_info["value"]))
        
        think "Add methods"
        for method_name, method_info in self.methods.items():
            code_lines.append("")
            params = ["self"] + method_info["parameters"]
            code_lines.append("    def " + method_name + "(" + ", ".join(params) + "):")
            
            for line in method_info["body"]:
                code_lines.append("        " + line)
        
        return "\n".join(code_lines)

think "Let's create a comprehensive reflection and dynamic analysis system"

class TestObject:
    function __init__(self):
        self.name = "Test Object"
        self.value = 42
        self.active = True
        self.data = {"key": "value"}
    
    function get_name(self):
        return self.name
    
    function set_value(self, new_value):
        self.value = new_value
    
    function process_data(self, input_data):
        return input_data * 2
    
    function __str__(self):
        return "TestObject(name=" + self.name + ", value=" + str(self.value) + ")"

think "Create test object for reflection"
test_obj = TestObject()
show "📦 Created test object: " + str(test_obj)

think "Analyze the object structure"
analyzer = ReflectionAnalyzer(test_obj)
analysis = analyzer.analyze_structure()

show "🔍 Object Analysis Results:"
show "  Object Type: " + analysis["object_type"]
show "  Memory Size: " + str(analysis["memory_size"]) + " bytes"
show "  Attributes:"
for attr_name, attr_info in analysis["attributes"].items():
    show "    " + attr_name + ": " + attr_info["type"] + " = " + attr_info["value"]

show "  Methods:"
for method_name, method_info in analysis["methods"].items():
    params = [param["name"] for param in method_info["parameters"]]
    show "    " + method_name + "(" + ", ".join(params) + ")"

show "  Inheritance Chain: " + " -> ".join(analysis["inheritance"])

think "Test dynamic modifications"
analyzer.modify_attribute("name", "Modified Test Object")
analyzer.modify_attribute("value", 100)

think "Add a new method dynamically"
def dynamic_method(self):
    return "This is a dynamically added method! Value: " + str(self.value)

analyzer.add_method("dynamic_method", dynamic_method)

think "Test the dynamically added method"
result = test_obj.dynamic_method()
show "🎯 Dynamic method result: " + result

think "Clone the object"
cloned_obj = analyzer.clone_object()
when cloned_obj:
    show "👥 Cloned object: " + str(cloned_obj)
    show "    Original value: " + str(test_obj.value)
    show "    Cloned value: " + str(cloned_obj.value)

think "Generate class definition"
class_def = analyzer.generate_class_definition()
show "🎨 Generated Class Definition:"
show "=" * 40
show class_def
show "=" * 40

think "Show modification history"
modifications = analyzer.get_modification_history()
show "📋 Modification History:"
for mod in modifications:
    show "  " + mod["type"] + ": " + str(mod)

think "Show analysis summary"
summary = analyzer.get_analysis_summary()
show "📊 Analysis Summary:"
for key, value in summary.items():
    show "  " + key + ": " + str(value)

think "Test dynamic class building"
class_builder = DynamicClassBuilder("DynamicPerson")

think "Add attributes to the dynamic class"
class_builder.add_attribute("name", "Unknown", "str")
class_builder.add_attribute("age", 0, "int")
class_builder.add_attribute("skills", [], "list")

think "Add methods to the dynamic class"
class_builder.add_method("greet", ["greeting"], [
    "return greeting + ', I am ' + self.name"
], "str")

class_builder.add_method("add_skill", ["skill"], [
    "self.skills.append(skill)",
    "return len(self.skills)"
], "int")

class_builder.add_method("get_info", [], [
    "return {",
    "    'name': self.name,",
    "    'age': self.age,",
    "    'skills': self.skills,",
    "    'skill_count': len(self.skills)",
    "}"
], "dict")

think "Build the dynamic class"
DynamicPerson = class_builder.build_class()

think "Test the dynamic class"
person = DynamicPerson()
person.name = "Alice"
person.age = 30

greeting = person.greet("Hello")
show "👋 Greeting: " + greeting

person.add_skill("Python")
person.add_skill("Sona")
person.add_skill("Machine Learning")

info = person.get_info()
show "📋 Person Info: " + str(info)

think "Generate code for the dynamic class"
generated_class_code = class_builder.generate_class_code()
show "🎨 Generated Dynamic Class Code:"
show "=" * 50
show generated_class_code
show "=" * 50

think "Analyze the dynamic class"
dynamic_analyzer = ReflectionAnalyzer(person)
dynamic_analysis = dynamic_analyzer.analyze_structure()

show "🔍 Dynamic Class Analysis:"
show "  Total attributes: " + str(len(dynamic_analysis["attributes"]))
show "  Total methods: " + str(len(dynamic_analysis["methods"]))
show "  Memory usage: " + str(dynamic_analysis["memory_size"]) + " bytes"

function get_current_timestamp():
    import time
    return time.time()

show "✅ Reflection and dynamic analysis completed successfully!"
```

### 💡 Learning Checkpoint 4
**🎯 What did we learn?**
- How to use reflection to analyze object structures at runtime
- How to dynamically modify object attributes and methods
- How to create dynamic classes with custom attributes and methods
- How to generate code based on object analysis
- How to build comprehensive object inspection and modification systems

### 🔄 Progress Update
```
Chapter 10 Progress: [████████░░] 80% Complete
├── ✅ Advanced Object System (3/3 sections) - COMPLETE!
├── ✅ Memory Management (3/3 sections) - COMPLETE!
├── ✅ Error Handling Patterns (3/3 sections) - COMPLETE!
├── ✅ Metaprogramming (3/3 sections) - COMPLETE!
├── ⚡ Performance Optimization (0/3 sections)
└── 🏆 Real-World Application (0/1 project)
```

---

## ⚡ Performance Optimization: Making Your Code Lightning Fast

### 🎯 Section Goal
Learn to profile, analyze, and optimize Sona applications for maximum performance while maintaining code readability and maintainability.

### 📊 Profiling and Bottleneck Identification

```sona
think "Performance optimization starts with understanding where time is spent"

class PerformanceProfiler:
    function __init__(enable_detailed_tracking):
        self.enable_detailed_tracking = enable_detailed_tracking
        self.call_stack = []
        self.timing_data = {}
        self.memory_snapshots = []
        self.function_calls = {}
        self.bottlenecks = []
        self.optimization_suggestions = []
    
    function start_timing(operation_name):
        import time
        
        timing_info = {
            "operation": operation_name,
            "start_time": time.time(),
            "start_memory": self.get_memory_usage(),
            "parent_operation": self.call_stack[-1] if self.call_stack else None
        }
        
        self.call_stack.append(operation_name)
        
        when self.enable_detailed_tracking:
            show "⏱️ Started timing: " + operation_name
        
        return timing_info
    
    function end_timing(timing_info):
        import time
        
        when not self.call_stack:
            show "⚠️ Warning: end_timing called without matching start_timing"
            return
        
        operation_name = self.call_stack.pop()
        end_time = time.time()
        end_memory = self.get_memory_usage()
        
        duration = end_time - timing_info["start_time"]
        memory_change = end_memory - timing_info["start_memory"]
        
        timing_result = {
            "operation": operation_name,
            "duration": duration,
            "memory_change": memory_change,
            "start_memory": timing_info["start_memory"],
            "end_memory": end_memory,
            "parent_operation": timing_info["parent_operation"]
        }
        
        when operation_name not in self.timing_data:
            self.timing_data[operation_name] = []
        
        self.timing_data[operation_name].append(timing_result)
        
        when self.enable_detailed_tracking:
            show "⏱️ Finished timing: " + operation_name + " (" + str(round(duration * 1000, 2)) + "ms)"
        
        return timing_result
    
    function get_memory_usage():
        import psutil
        import os
        
        try:
            process = psutil.Process(os.getpid())
            return process.memory_info().rss / 1024 / 1024  # MB
        except:
            return 0
    
    function profile_function(func):
        think "Decorator for automatic function profiling"
        
        def wrapper(*args, **kwargs):
            function_name = func.__name__
            
            think "Track function call count"
            self.function_calls[function_name] = self.function_calls.get(function_name, 0) + 1
            
            timing_info = self.start_timing(function_name)
            
            try:
                result = func(*args, **kwargs)
                return result
            finally:
                self.end_timing(timing_info)
        
        return wrapper
    
    function take_memory_snapshot(label):
        snapshot = {
            "label": label,
            "timestamp": time.time(),
            "memory_usage": self.get_memory_usage(),
            "active_operations": len(self.call_stack)
        }
        
        self.memory_snapshots.append(snapshot)
        show "📸 Memory snapshot '" + label + "': " + str(snapshot["memory_usage"]) + " MB"
        
        return snapshot
    
    function analyze_performance():
        think "Analyze collected performance data"
        
        analysis = {
            "total_operations": len(self.timing_data),
            "operation_stats": {},
            "bottlenecks": [],
            "memory_analysis": {},
            "recommendations": []
        }
        
        think "Analyze each operation"
        for operation_name, timing_list in self.timing_data.items():
            durations = [t["duration"] for t in timing_list]
            memory_changes = [t["memory_change"] for t in timing_list]
            
            operation_stats = {
                "call_count": len(timing_list),
                "total_time": sum(durations),
                "average_time": sum(durations) / len(durations),
                "min_time": min(durations),
                "max_time": max(durations),
                "total_memory_change": sum(memory_changes),
                "average_memory_change": sum(memory_changes) / len(memory_changes)
            }
            
            analysis["operation_stats"][operation_name] = operation_stats
        
        think "Identify bottlenecks"
        sorted_operations = sorted(
            analysis["operation_stats"].items(),
            key=lambda x: x[1]["total_time"],
            reverse=True
        )
        
        for operation_name, stats in sorted_operations[:5]:
            bottleneck = {
                "operation": operation_name,
                "total_time": stats["total_time"],
                "percentage_of_total": 0,
                "optimization_potential": "high" if stats["total_time"] > 0.1 else "medium"
            }
            
            analysis["bottlenecks"].append(bottleneck)
        
        think "Generate optimization recommendations"
        for operation_name, stats in analysis["operation_stats"].items():
            recommendations = []
            
            when stats["average_time"] > 0.05:
                recommendations.append("Consider optimizing " + operation_name + " - average time is " + str(round(stats["average_time"] * 1000, 2)) + "ms")
            
            when stats["call_count"] > 100:
                recommendations.append("Consider caching results for " + operation_name + " - called " + str(stats["call_count"]) + " times")
            
            when stats["total_memory_change"] > 10:
                recommendations.append("Consider memory optimization for " + operation_name + " - uses " + str(round(stats["total_memory_change"], 2)) + " MB")
            
            analysis["recommendations"].extend(recommendations)
        
        return analysis
    
    function generate_performance_report():
        analysis = self.analyze_performance()
        
        report_lines = []
        report_lines.append("📊 PERFORMANCE ANALYSIS REPORT")
        report_lines.append("=" * 40)
        report_lines.append("")
        
        report_lines.append("🔍 OVERVIEW")
        report_lines.append("Total operations tracked: " + str(analysis["total_operations"]))
        report_lines.append("Total function calls tracked: " + str(sum(self.function_calls.values())))
        report_lines.append("")
        
        report_lines.append("⏱️ TIMING ANALYSIS")
        for operation_name, stats in analysis["operation_stats"].items():
            report_lines.append("  " + operation_name + ":")
            report_lines.append("    Calls: " + str(stats["call_count"]))
            report_lines.append("    Total time: " + str(round(stats["total_time"] * 1000, 2)) + "ms")
            report_lines.append("    Average time: " + str(round(stats["average_time"] * 1000, 2)) + "ms")
            report_lines.append("    Memory change: " + str(round(stats["total_memory_change"], 2)) + " MB")
            report_lines.append("")
        
        report_lines.append("🚨 BOTTLENECKS")
        for bottleneck in analysis["bottlenecks"]:
            report_lines.append("  " + bottleneck["operation"] + ": " + str(round(bottleneck["total_time"] * 1000, 2)) + "ms (" + bottleneck["optimization_potential"] + " priority)")
        
        report_lines.append("")
        report_lines.append("💡 RECOMMENDATIONS")
        for recommendation in analysis["recommendations"]:
            report_lines.append("  • " + recommendation)
        
        return "\n".join(report_lines)
    
    function get_timing_summary():
        summary = {}
        
        for operation_name, timing_list in self.timing_data.items():
            durations = [t["duration"] for t in timing_list]
            summary[operation_name] = {
                "calls": len(timing_list),
                "total_ms": round(sum(durations) * 1000, 2),
                "avg_ms": round((sum(durations) / len(durations)) * 1000, 2)
            }
        
        return summary

think "Let's create a performance testing scenario"

profiler = PerformanceProfiler(enable_detailed_tracking=True)

think "Create some test functions to profile"
@profiler.profile_function
def cpu_intensive_task(iterations):
    think "Simulate CPU-intensive work"
    result = 0
    for i in range(iterations):
        result += i * i
    return result

@profiler.profile_function
def memory_intensive_task(size):
    think "Simulate memory-intensive work"
    large_list = []
    for i in range(size):
        large_list.append([i] * 100)
    return len(large_list)

@profiler.profile_function
def io_simulation_task(operations):
    think "Simulate I/O operations"
    import time
    results = []
    
    for i in range(operations):
        time.sleep(0.001)  # Simulate I/O delay
        results.append("Operation " + str(i) + " completed")
    
    return results

@profiler.profile_function
def nested_operation_task(depth):
    think "Simulate nested operations"
    
    when depth <= 0:
        return 1
    
    timing_info = profiler.start_timing("nested_recursion_" + str(depth))
    result = depth * nested_operation_task(depth - 1)
    profiler.end_timing(timing_info)
    
    return result

think "Run performance tests"
show "🧪 Starting performance tests..."

profiler.take_memory_snapshot("test_start")

think "Test 1: CPU-intensive operations"
show "🔢 Testing CPU-intensive operations..."
cpu_result = cpu_intensive_task(10000)
show "   Result: " + str(cpu_result)

profiler.take_memory_snapshot("after_cpu_test")

think "Test 2: Memory-intensive operations"
show "💾 Testing memory-intensive operations..."
memory_result = memory_intensive_task(1000)
show "   Result: " + str(memory_result)

profiler.take_memory_snapshot("after_memory_test")

think "Test 3: I/O simulation"
show "📡 Testing I/O simulation..."
io_result = io_simulation_task(10)
show "   Result: " + str(len(io_result)) + " operations completed"

profiler.take_memory_snapshot("after_io_test")

think "Test 4: Nested operations"
show "🔄 Testing nested operations..."
nested_result = nested_operation_task(5)
show "   Result: " + str(nested_result)

profiler.take_memory_snapshot("test_end")

think "Generate performance report"
report = profiler.generate_performance_report()
show report

think "Show timing summary"
summary = profiler.get_timing_summary()
show "📊 Quick Timing Summary:"
for operation, stats in summary.items():
    show "  " + operation + ": " + str(stats["calls"]) + " calls, " + str(stats["total_ms"]) + "ms total, " + str(stats["avg_ms"]) + "ms avg"

think "Show memory progression"
show "📈 Memory Usage Progression:"
for snapshot in profiler.memory_snapshots:
    show "  " + snapshot["label"] + ": " + str(snapshot["memory_usage"]) + " MB"

show "✅ Performance profiling completed!"
```

### 🚀 Optimization Strategies and Techniques

```sona
think "Apply systematic optimization strategies to improve performance"

class OptimizationEngine:
    function __init__(profiler):
        self.profiler = profiler
        self.optimization_strategies = {}
        self.applied_optimizations = []
        self.performance_gains = {}
    
    function register_optimization_strategy(strategy_name, strategy_function, description):
        self.optimization_strategies[strategy_name] = {
            "function": strategy_function,
            "description": description,
            "applied_count": 0
        }
        show "📝 Registered optimization strategy: " + strategy_name
    
    function apply_optimization(strategy_name, target_function, *args, **kwargs):
        when strategy_name not in self.optimization_strategies:
            show "❌ Unknown optimization strategy: " + strategy_name
            return None
        
        strategy = self.optimization_strategies[strategy_name]
        
        think "Measure performance before optimization"
        before_timing = self.profiler.start_timing("before_" + strategy_name)
        original_result = target_function(*args, **kwargs)
        before_result = self.profiler.end_timing(before_timing)
        
        think "Apply optimization"
        optimized_function = strategy["function"](target_function)
        
        think "Measure performance after optimization"
        after_timing = self.profiler.start_timing("after_" + strategy_name)
        optimized_result = optimized_function(*args, **kwargs)
        after_result = self.profiler.end_timing(after_timing)
        
        think "Calculate performance gain"
        time_improvement = before_result["duration"] - after_result["duration"]
        memory_improvement = before_result["memory_change"] - after_result["memory_change"]
        
        optimization_record = {
            "strategy": strategy_name,
            "time_improvement": time_improvement,
            "memory_improvement": memory_improvement,
            "percentage_improvement": (time_improvement / before_result["duration"]) * 100 if before_result["duration"] > 0 else 0,
            "original_time": before_result["duration"],
            "optimized_time": after_result["duration"]
        }
        
        self.applied_optimizations.append(optimization_record)
        strategy["applied_count"] += 1
        
        show "✅ Applied " + strategy_name + " optimization"
        show "   Time improvement: " + str(round(time_improvement * 1000, 2)) + "ms (" + str(round(optimization_record["percentage_improvement"], 1)) + "%)"
        show "   Memory improvement: " + str(round(memory_improvement, 2)) + " MB"
        
        return optimized_function
    
    function get_optimization_report():
        report_lines = []
        report_lines.append("🚀 OPTIMIZATION REPORT")
        report_lines.append("=" * 30)
        report_lines.append("")
        
        total_time_saved = sum(opt["time_improvement"] for opt in self.applied_optimizations)
        total_memory_saved = sum(opt["memory_improvement"] for opt in self.applied_optimizations)
        
        report_lines.append("📊 OVERALL IMPROVEMENTS")
        report_lines.append("Total time saved: " + str(round(total_time_saved * 1000, 2)) + "ms")
        report_lines.append("Total memory saved: " + str(round(total_memory_saved, 2)) + " MB")
        report_lines.append("Optimizations applied: " + str(len(self.applied_optimizations)))
        report_lines.append("")
        
        report_lines.append("📋 OPTIMIZATION DETAILS")
        for opt in self.applied_optimizations:
            report_lines.append("  " + opt["strategy"] + ":")
            report_lines.append("    Time: " + str(round(opt["original_time"] * 1000, 2)) + "ms → " + str(round(opt["optimized_time"] * 1000, 2)) + "ms")
            report_lines.append("    Improvement: " + str(round(opt["percentage_improvement"], 1)) + "%")
            report_lines.append("")
        
        return "\n".join(report_lines)

think "Define optimization strategies"

def memoization_strategy(func):
    think "Memoization caches function results to avoid redundant calculations"
    
    cache = {}
    
    def memoized_wrapper(*args, **kwargs):
        think "Create cache key from arguments"
        key = str(args) + str(sorted(kwargs.items()))
        
        when key in cache:
            return cache[key]
        
        result = func(*args, **kwargs)
        cache[key] = result
        return result
    
    return memoized_wrapper

def lazy_evaluation_strategy(func):
    think "Lazy evaluation defers computation until results are actually needed"
    
    def lazy_wrapper(*args, **kwargs):
        class LazyResult:
            def __init__(self):
                self._computed = False
                self._result = None
            
            def get_result(self):
                when not self._computed:
                    self._result = func(*args, **kwargs)
                    self._computed = True
                return self._result
        
        return LazyResult()
    
    return lazy_wrapper

def batch_processing_strategy(func):
    think "Batch processing processes multiple items together for efficiency"
    
    def batch_wrapper(*args, **kwargs):
        think "Check if we have a list of items to process"
        when len(args) > 0 and isinstance(args[0], list):
            items = args[0]
            results = []
            
            think "Process items in batches of 10"
            batch_size = 10
            for i in range(0, len(items), batch_size):
                batch = items[i:i + batch_size]
                batch_results = [func(item, *args[1:], **kwargs) for item in batch]
                results.extend(batch_results)
            
            return results
        else:
            return func(*args, **kwargs)
    
    return batch_wrapper

def caching_strategy(func):
    think "Simple caching strategy with expiration"
    
    cache = {}
    cache_expiry = {}
    
    def cached_wrapper(*args, **kwargs):
        import time
        
        key = str(args) + str(sorted(kwargs.items()))
        current_time = time.time()
        
        think "Check if we have a valid cached result"
        when key in cache and key in cache_expiry:
            when current_time < cache_expiry[key]:
                return cache[key]
        
        think "Compute new result and cache it"
        result = func(*args, **kwargs)
        cache[key] = result
        cache_expiry[key] = current_time + 60  # Cache for 60 seconds
        
        return result
    
    return cached_wrapper

think "Let's test optimization strategies"

optimizer = OptimizationEngine(profiler)

think "Register optimization strategies"
optimizer.register_optimization_strategy("memoization", memoization_strategy, "Cache function results to avoid redundant calculations")
optimizer.register_optimization_strategy("lazy_evaluation", lazy_evaluation_strategy, "Defer computation until results are needed")
optimizer.register_optimization_strategy("batch_processing", batch_processing_strategy, "Process multiple items together")
optimizer.register_optimization_strategy("caching", caching_strategy, "Cache results with expiration")

think "Create test functions that can benefit from optimization"
def fibonacci_recursive(n):
    think "Inefficient recursive fibonacci - perfect for memoization"
    when n <= 1:
        return n
    return fibonacci_recursive(n - 1) + fibonacci_recursive(n - 2)

def expensive_calculation(x):
    think "Expensive calculation that can benefit from caching"
    result = 0
    for i in range(x * 1000):
        result += i * i
    return result

def data_processor(items):
    think "Process a list of items - can benefit from batch processing"
    results = []
    for item in items:
        think "Simulate processing time"
        processed = item * 2 + 1
        results.append(processed)
    return results

think "Test optimizations"
show "🧪 Testing optimization strategies..."

think "Test 1: Memoization on recursive function"
show "🔄 Testing memoization optimization..."
optimized_fibonacci = optimizer.apply_optimization("memoization", fibonacci_recursive, 20)

think "Test multiple calls to see memoization benefit"
result1 = optimized_fibonacci(15)
result2 = optimized_fibonacci(15)  # Should be cached
show "Fibonacci results: " + str(result1) + ", " + str(result2)

think "Test 2: Caching on expensive calculation"
show "💰 Testing caching optimization..."
optimized_calculation = optimizer.apply_optimization("caching", expensive_calculation, 100)

think "Test 3: Batch processing on list operations"
show "📦 Testing batch processing optimization..."
test_data = list(range(50))
optimized_processor = optimizer.apply_optimization("batch_processing", data_processor, test_data)

think "Generate optimization report"
optimization_report = optimizer.get_optimization_report()
show optimization_report

think "Show final performance summary"
final_summary = profiler.get_timing_summary()
show "📊 Final Performance Summary:"
for operation, stats in final_summary.items():
    show "  " + operation + ": " + str(stats["total_ms"]) + "ms total"

show "✅ Optimization testing completed!"
```

### 💡 Learning Checkpoint 5
**🎯 What did we learn?**
- How to build comprehensive performance profiling systems
- How to identify bottlenecks and performance issues
- How to implement optimization strategies like memoization and caching
- How to measure performance improvements quantitatively
- How to create systematic optimization workflows

### 🏆 Real-World Application: Building a High-Performance Task Management System

```sona
think "Let's build a comprehensive task management system using all advanced features"

class AdvancedTaskManager:
    function __init__(self):
        self.tasks = {}
        self.task_history = []
        self.performance_profiler = PerformanceProfiler(enable_detailed_tracking=False)
        self.optimization_engine = OptimizationEngine(self.performance_profiler)
        self.error_handler = ErrorHandler(SimpleLogger())
        self.memory_manager = MemoryEfficientDataProcessor()
        self.next_task_id = 1
        
        think "Set up optimization strategies"
        self.setup_optimizations()
        
        think "Set up error handling"
        self.setup_error_handling()
        
        show "🎯 Advanced Task Manager initialized with full feature set"
    
    function setup_optimizations(self):
        think "Register optimization strategies for task operations"
        
        self.optimization_engine.register_optimization_strategy(
            "task_caching", 
            self.create_task_cache_strategy(),
            "Cache frequently accessed tasks"
        )
        
        self.optimization_engine.register_optimization_strategy(
            "bulk_processing",
            self.create_bulk_processing_strategy(),
            "Process multiple tasks efficiently"
        )
    
    function setup_error_handling(self):
        think "Set up comprehensive error handling"
        
        self.error_handler.register_handler(TaskNotFoundError, function(error):
            show "📋 Task not found handler activated"
            return {"handled": True, "suggested_action": "check_task_list"}
        )
        
        self.error_handler.register_handler(TaskValidationError, function(error):
            show "✅ Task validation handler activated"
            return {"handled": True, "suggested_action": "fix_task_data"}
        )
    
    @performance_profiler.profile_function
    def create_task(self, title, description, priority, due_date, tags):
        think "Create a new task with validation and error handling"
        
        timing_info = self.performance_profiler.start_timing("task_creation")
        
        try:
            think "Validate task data"
            validation_result = self.validate_task_data({
                "title": title,
                "description": description,
                "priority": priority,
                "due_date": due_date,
                "tags": tags
            })
            
            when not validation_result["is_valid"]:
                raise TaskValidationError("Invalid task data", validation_result["errors"])
            
            think "Create task object"
            task_id = self.next_task_id
            self.next_task_id += 1
            
            task = {
                "id": task_id,
                "title": title,
                "description": description,
                "priority": priority,
                "due_date": due_date,
                "tags": tags,
                "status": "pending",
                "created_at": get_current_timestamp(),
                "updated_at": get_current_timestamp(),
                "completed_at": None,
                "metadata": {
                    "creation_method": "manual",
                    "version": 1
                }
            }
            
            self.tasks[task_id] = task
            
            think "Add to history"
            self.task_history.append({
                "action": "created",
                "task_id": task_id,
                "timestamp": get_current_timestamp(),
                "task_data": task.copy()
            })
            
            show "✅ Created task: " + title + " (ID: " + str(task_id) + ")"
            
            return task
            
        except Exception as e:
            result = self.error_handler.handle_error(e)
            show "❌ Failed to create task: " + str(e)
            raise e
        
        finally:
            self.performance_profiler.end_timing(timing_info)
    
    function validate_task_data(self, task_data):
        think "Comprehensive task validation"
        
        errors = []
        
        think "Required fields validation"
        required_fields = ["title", "description", "priority"]
        for field in required_fields:
            when field not in task_data or not task_data[field]:
                errors.append("Missing required field: " + field)
        
        think "Priority validation"
        when "priority" in task_data:
            valid_priorities = ["low", "medium", "high", "urgent"]
            when task_data["priority"] not in valid_priorities:
                errors.append("Invalid priority. Must be one of: " + str(valid_priorities))
        
        think "Title length validation"
        when "title" in task_data:
            title_length = len(task_data["title"])
            when title_length < 3 or title_length > 100:
                errors.append("Title must be between 3 and 100 characters")
        
        think "Tags validation"
        when "tags" in task_data and task_data["tags"]:
            when not isinstance(task_data["tags"], list):
                errors.append("Tags must be a list")
            else:
                for tag in task_data["tags"]:
                    when not isinstance(tag, str) or len(tag) < 1:
                        errors.append("Each tag must be a non-empty string")
        
        return {
            "is_valid": len(errors) == 0,
            "errors": errors
        }
    
    @performance_profiler.profile_function
    def get_task(self, task_id):
        think "Get task with error handling"
        
        timing_info = self.performance_profiler.start_timing("task_retrieval")
        
        try:
            when task_id not in self.tasks:
                raise TaskNotFoundError("Task not found", task_id)
            
            task = self.tasks[task_id]
            
            think "Add access history"
            self.task_history.append({
                "action": "accessed",
                "task_id": task_id,
                "timestamp": get_current_timestamp()
            })
            
            return task
            
        except Exception as e:
            self.error_handler.handle_error(e)
            raise e
        
        finally:
            self.performance_profiler.end_timing(timing_info)
    
    @performance_profiler.profile_function
    def update_task(self, task_id, updates):
        think "Update task with validation and history tracking"
        
        timing_info = self.performance_profiler.start_timing("task_update")
        
        try:
            when task_id not in self.tasks:
                raise TaskNotFoundError("Task not found", task_id)
            
            task = self.tasks[task_id]
            old_data = task.copy()
            
            think "Validate updates"
            validation_result = self.validate_task_data(updates)
            when not validation_result["is_valid"]:
                raise TaskValidationError("Invalid update data", validation_result["errors"])
            
            think "Apply updates"
            for key, value in updates.items():
                task[key] = value
            
            task["updated_at"] = get_current_timestamp()
            task["metadata"]["version"] += 1
            
            think "Record history"
            self.task_history.append({
                "action": "updated",
                "task_id": task_id,
                "timestamp": get_current_timestamp(),
                "old_data": old_data,
                "new_data": task.copy(),
                "changes": updates
            })
            
            show "✅ Updated task " + str(task_id)
            
            return task
            
        except Exception as e:
            self.error_handler.handle_error(e)
            raise e
        
        finally:
            self.performance_profiler.end_timing(timing_info)
    
    @performance_profiler.profile_function
    def search_tasks(self, filters, sort_by, limit):
        think "Advanced task search with filtering and sorting"
        
        timing_info = self.performance_profiler.start_timing("task_search")
        
        try:
            matching_tasks = []
            
            for task_id, task in self.tasks.items():
                matches = True
                
                think "Apply filters"
                for filter_key, filter_value in filters.items():
                    when filter_key == "status":
                        when task["status"] != filter_value:
                            matches = False
                            break
                    elif filter_key == "priority":
                        when task["priority"] != filter_value:
                            matches = False
                            break
                    elif filter_key == "tags":
                        when not any(tag in task["tags"] for tag in filter_value):
                            matches = False
                            break
                    elif filter_key == "title_contains":
                        when filter_value.lower() not in task["title"].lower():
                            matches = False
                            break
                
                when matches:
                    matching_tasks.append(task)
            
            think "Sort results"
            when sort_by == "created_at":
                matching_tasks.sort(key=lambda x: x["created_at"], reverse=True)
            elif sort_by == "updated_at":
                matching_tasks.sort(key=lambda x: x["updated_at"], reverse=True)
            elif sort_by == "priority":
                priority_order = {"urgent": 0, "high": 1, "medium": 2, "low": 3}
                matching_tasks.sort(key=lambda x: priority_order.get(x["priority"], 4))
            elif sort_by == "title":
                matching_tasks.sort(key=lambda x: x["title"])
            
            think "Apply limit"
            when limit and len(matching_tasks) > limit:
                matching_tasks = matching_tasks[:limit]
            
            show "🔍 Found " + str(len(matching_tasks)) + " matching tasks"
            
            return matching_tasks
            
        except Exception as e:
            self.error_handler.handle_error(e)
            raise e
        
        finally:
            self.performance_profiler.end_timing(timing_info)
    
    function get_analytics(self):
        think "Generate comprehensive analytics"
        
        timing_info = self.performance_profiler.start_timing("analytics_generation")
        
        try:
            analytics = {
                "total_tasks": len(self.tasks),
                "status_distribution": {},
                "priority_distribution": {},
                "completion_rate": 0,
                "average_completion_time": 0,
                "most_used_tags": {},
                "recent_activity": [],
                "performance_metrics": {}
            }
            
            think "Calculate status distribution"
            for task in self.tasks.values():
                status = task["status"]
                analytics["status_distribution"][status] = analytics["status_distribution"].get(status, 0) + 1
            
            think "Calculate priority distribution"
            for task in self.tasks.values():
                priority = task["priority"]
                analytics["priority_distribution"][priority] = analytics["priority_distribution"].get(priority, 0) + 1
            
            think "Calculate completion rate"
            completed_tasks = sum(1 for task in self.tasks.values() if task["status"] == "completed")
            analytics["completion_rate"] = (completed_tasks / len(self.tasks)) * 100 if self.tasks else 0
            
            think "Calculate average completion time"
            completion_times = []
            for task in self.tasks.values():
                when task["status"] == "completed" and task["completed_at"]:
                    completion_time = task["completed_at"] - task["created_at"]
                    completion_times.append(completion_time)
            
            analytics["average_completion_time"] = sum(completion_times) / len(completion_times) if completion_times else 0
            
            think "Find most used tags"
            tag_counts = {}
            for task in self.tasks.values():
                for tag in task["tags"]:
                    tag_counts[tag] = tag_counts.get(tag, 0) + 1
            
            analytics["most_used_tags"] = dict(sorted(tag_counts.items(), key=lambda x: x[1], reverse=True)[:10])
            
            think "Get recent activity"
            recent_history = sorted(self.task_history, key=lambda x: x["timestamp"], reverse=True)[:20]
            analytics["recent_activity"] = recent_history
            
            think "Add performance metrics"
            analytics["performance_metrics"] = self.performance_profiler.get_timing_summary()
            
            return analytics
            
        except Exception as e:
            self.error_handler.handle_error(e)
            raise e
        
        finally:
            self.performance_profiler.end_timing(timing_info)
    
    function generate_performance_report(self):
        return self.performance_profiler.generate_performance_report()
    
    function get_optimization_report(self):
        return self.optimization_engine.get_optimization_report()
    
    function create_task_cache_strategy(self):
        think "Create caching strategy for frequently accessed tasks"
        
        def cache_strategy(func):
            cache = {}
            
            def cached_wrapper(*args, **kwargs):
                key = str(args) + str(kwargs)
                
                when key in cache:
                    return cache[key]
                
                result = func(*args, **kwargs)
                cache[key] = result
                return result
            
            return cached_wrapper
        
        return cache_strategy
    
    function create_bulk_processing_strategy(self):
        think "Create bulk processing strategy for multiple tasks"
        
        def bulk_strategy(func):
            def bulk_wrapper(*args, **kwargs):
                when len(args) > 1 and isinstance(args[1], list):
                    think "Process multiple items in bulk"
                    results = []
                    for item in args[1]:
                        result = func(args[0], item, *args[2:], **kwargs)
                        results.append(result)
                    return results
                else:
                    return func(*args, **kwargs)
            
            return bulk_wrapper
        
        return bulk_strategy

think "Define custom exception classes"
class TaskNotFoundError(Exception):
    function __init__(self, message, task_id):
        super().__init__(message)
        self.task_id = task_id

class TaskValidationError(Exception):
    function __init__(self, message, errors):
        super().__init__(message)
        self.errors = errors

think "Let's test our advanced task management system"
show "🚀 Testing Advanced Task Management System..."

task_manager = AdvancedTaskManager()

think "Test 1: Create various tasks"
try:
    task1 = task_manager.create_task(
        "Implement user authentication",
        "Add JWT-based authentication to the API",
        "high",
        "2025-07-20",
        ["backend", "security", "api"]
    )
    
    task2 = task_manager.create_task(
        "Design dashboard UI",
        "Create mockups and wireframes for the admin dashboard",
        "medium",
        "2025-07-18",
        ["frontend", "ui", "design"]
    )
    
    task3 = task_manager.create_task(
        "Write documentation",
        "Complete API documentation with examples",
        "low",
        "2025-07-25",
        ["documentation", "api"]
    )
    
    show "✅ Successfully created 3 tasks"
    
except Exception as e:
    show "❌ Error creating tasks: " + str(e)

think "Test 2: Search and filter tasks"
try:
    high_priority_tasks = task_manager.search_tasks(
        {"priority": "high"},
        "created_at",
        10
    )
    
    backend_tasks = task_manager.search_tasks(
        {"tags": ["backend"]},
        "title",
        10
    )
    
    show "✅ Search tests completed"
    
except Exception as e:
    show "❌ Error searching tasks: " + str(e)

think "Test 3: Update tasks"
try:
    task_manager.update_task(task1["id"], {
        "status": "in_progress",
        "description": "Add JWT-based authentication to the API with refresh tokens"
    })
    
    show "✅ Task update completed"
    
except Exception as e:
    show "❌ Error updating task: " + str(e)

think "Test 4: Generate analytics"
try:
    analytics = task_manager.get_analytics()
    
    show "📊 Task Analytics:"
    show "  Total tasks: " + str(analytics["total_tasks"])
    show "  Completion rate: " + str(round(analytics["completion_rate"], 1)) + "%"
    show "  Status distribution: " + str(analytics["status_distribution"])
    show "  Priority distribution: " + str(analytics["priority_distribution"])
    show "  Most used tags: " + str(list(analytics["most_used_tags"].keys())[:5])
    
except Exception as e:
    show "❌ Error generating analytics: " + str(e)

think "Test 5: Performance analysis"
performance_report = task_manager.generate_performance_report()
show "📈 Performance Report:"
show performance_report

think "Test 6: Error handling"
try:
    task_manager.get_task(999)  # Non-existent task
except TaskNotFoundError as e:
    show "✅ Error handling working correctly for non-existent task"

try:
    task_manager.create_task("", "", "invalid_priority", "", [])  # Invalid task
except TaskValidationError as e:
    show "✅ Error handling working correctly for invalid task data"

show "🎯 Advanced Task Management System testing completed!"
show "✅ All advanced features integrated successfully:"
show "  - Advanced object system with dynamic behavior"
show "  - Memory-efficient data processing"
show "  - Comprehensive error handling with recovery"
show "  - Metaprogramming for code generation"
show "  - Performance profiling and optimization"
show "  - Real-world application architecture"
```

### 🎉 Chapter 10 Complete!

**🏆 Congratulations! You've mastered advanced Sona programming!**

### 🔄 Final Progress Update
```
Chapter 10 Progress: [██████████] 100% Complete ✅
├── ✅ Advanced Object System (3/3 sections) - COMPLETE!
├── ✅ Memory Management (3/3 sections) - COMPLETE!
├── ✅ Error Handling Patterns (3/3 sections) - COMPLETE!
├── ✅ Metaprogramming (3/3 sections) - COMPLETE!
├── ✅ Performance Optimization (3/3 sections) - COMPLETE!
└── ✅ Real-World Application (1/1 project) - COMPLETE!
```

### 🎯 What You've Accomplished

You've successfully learned how to:

- **🏗️ Build sophisticated object systems** with property descriptors, dynamic modification, and lifecycle management
- **💾 Manage memory efficiently** with custom allocators, profiling, and optimization techniques
- **🛡️ Handle errors gracefully** with circuit breakers, retry strategies, and comprehensive recovery systems
- **🎨 Use metaprogramming** for code generation, API builders, and dynamic analysis
- **⚡ Optimize performance** with profiling, bottleneck identification, and systematic optimization strategies
- **🏆 Create enterprise-grade applications** that combine all advanced features for production use

### 🚀 Next Steps

Ready to continue your Sona journey? Here are your options:

1. **📚 Continue to Chapter 11** - Web Development with Sona
2. **🔄 Review and Practice** - Reinforce these advanced concepts
3. **🛠️ Build Your Own Project** - Apply these skills to create something amazing
4. **👥 Join the Community** - Share your progress and help others learn

### 💡 Remember

Advanced programming isn't about complexity—it's about building reliable, maintainable, and efficient systems that solve real problems. You now have the tools to create professional-grade applications with Sona!

---

*Keep learning, keep building, and keep making the world more accessible through code! 🌟*
    function __init__():
        self.analysis_results = {}
        self.modification_history = []
    
    function analyze_object(obj):
        think "Analyze an object's structure and capabilities"
        
        obj_type = type(obj)
        analysis = {
            "type": obj_type.__name__,
            "module": obj_type.__module__,
            "attributes": [],
            "methods": [],
            "properties": [],
            "inheritance": [],
            "memory_usage": sys.getsizeof(obj)
        }
        
        think "Analyze attributes and methods"
        for attr_name in dir(obj):
            attr_value = getattr(obj, attr_name)
            
            when not attr_name.startswith('_'):
                when callable(attr_value):
                    method_info = {
                        "name": attr_name,
                        "signature": str(inspect.signature(attr_value)) if hasattr(inspect, 'signature') else "unknown",
                        "docstring": attr_value.__doc__ or "No documentation",
                        "is_static": isinstance(inspect.getattr_static(obj, attr_name), staticmethod),
                        "is_class_method": isinstance(inspect.getattr_static(obj, attr_name), classmethod)
                    }
                    analysis["methods"].append(method_info)
                else:
                    attr_info = {
                        "name": attr_name,
                        "type": type(attr_value).__name__,
                        "value": str(attr_value)[:100] + "..." if len(str(attr_value)) > 100 else str(attr_value),
                        "is_property": isinstance(inspect.getattr_static(obj, attr_name), property)
                    }
                    analysis["attributes"].append(attr_info)
        
        think "Analyze inheritance hierarchy"
        for base in obj_type.__mro__:
            analysis["inheritance"].append(base.__name__)
        
        self.analysis_results[id(obj)] = analysis
        show "🔍 Analyzed object: " + obj_type.__name__
        
        return analysis
    
    function modify_object(obj, modification_type, **kwargs):
        think "Dynamically modify an object"
        
        modification = {
            "timestamp": time.time(),
            "object_id": id(obj),
            "object_type": type(obj).__name__,
            "modification_type": modification_type,
            "details": kwargs
        }
        
        try:
            when modification_type == "add_method":
                method_name = kwargs["method_name"]
                method_func = kwargs["method_func"]
                setattr(obj, method_name, method_func)
                show "➕ Added method '" + method_name + "' to " + type(obj).__name__
            
            elif modification_type == "add_attribute":
                attr_name = kwargs["attr_name"]
                attr_value = kwargs["attr_value"]
                setattr(obj, attr_name, attr_value)
                show "➕ Added attribute '" + attr_name + "' to " + type(obj).__name__
            
            elif modification_type == "modify_method":
                method_name = kwargs["method_name"]
                new_method = kwargs["new_method"]
                original_method = getattr(obj, method_name)
                
                # Store original method for potential rollback
                modification["original_method"] = original_method
                
                setattr(obj, method_name, new_method)
                show "🔄 Modified method '" + method_name + "' in " + type(obj).__name__
            
            elif modification_type == "remove_attribute":
                attr_name = kwargs["attr_name"]
                when hasattr(obj, attr_name):
                    delattr(obj, attr_name)
                    show "➖ Removed attribute '" + attr_name + "' from " + type(obj).__name__
            
            modification["success"] = True
            
        except Exception as e:
            modification["success"] = False
            modification["error"] = str(e)
            show "❌ Failed to modify object: " + str(e)
        
        self.modification_history.append(modification)
        return modification["success"]
    
    function create_proxy(obj, intercept_config):
        think "Create a proxy object that intercepts method calls"
        
        class ObjectProxy:
            function __init__(self, target, analyzer, config):
                self._target = target
                self._analyzer = analyzer
                self._config = config
                self._call_history = []
            
            function __getattr__(self, name):
                attr = getattr(self._target, name)
                
                when callable(attr):
                    def intercepted_method(*args, **kwargs):
                        call_info = {
                            "method": name,
                            "args": args,
                            "kwargs": kwargs,
                            "timestamp": time.time()
                        }
                        
                        think "Pre-call interception"
                        when "before_call" in self._config:
                            self._config["before_call"](name, args, kwargs)
                        
                        try:
                            result = attr(*args, **kwargs)
                            call_info["result"] = result
                            call_info["success"] = True
                            
                            think "Post-call interception"
                            when "after_call" in self._config:
                                self._config["after_call"](name, args, kwargs, result)
                            
                            return result
                            
                        except Exception as e:
                            call_info["error"] = str(e)
                            call_info["success"] = False
                            
                            when "on_error" in self._config:
                                self._config["on_error"](name, args, kwargs, e)
                            
                            raise e
                        
                        finally:
                            self._call_history.append(call_info)
                    
                    return intercepted_method
                else:
                    return attr
            
            function get_call_history(self):
                return self._call_history
        
        return ObjectProxy(obj, self, intercept_config)
    
    function generate_mock(original_obj, mock_config):
        think "Generate a mock object based on the original's interface"
        
        class MockObject:
            function __init__(self, config):
                self._config = config
                self._call_count = {}
            
            function __getattr__(self, name):
                when name in self._config:
                    mock_behavior = self._config[name]
                    
                    when callable(mock_behavior):
                        return mock_behavior
                    else:
                        return mock_behavior
                else:
                    def default_mock(*args, **kwargs):
                        self._call_count[name] = self._call_count.get(name, 0) + 1
                        show "📞 Mock called: " + name + " (call #" + str(self._call_count[name]) + ")"
                        return None
                    
                    return default_mock
            
            function get_call_count(self, method_name):
                return self._call_count.get(method_name, 0)
        
        return MockObject(mock_config)
    
    function get_analysis_summary(self):
        return {
            "total_objects_analyzed": len(self.analysis_results),
            "total_modifications": len(self.modification_history),
            "successful_modifications": sum(1 for mod in self.modification_history if mod["success"]),
            "failed_modifications": sum(1 for mod in self.modification_history if not mod["success"])
        }

think "Let's demonstrate advanced reflection capabilities"

analyzer = ReflectionAnalyzer()

think "Create a sample class to analyze"
class SampleService:
    function __init__(self):
        self.data = []
        self.counter = 0
    
    function add_item(self, item):
        self.data.append(item)
        self.counter += 1
        return len(self.data)
    
    function get_items(self):
        return self.data.copy()
    
    function clear(self):
        self.data = []
        self.counter = 0

service = SampleService()

think "Analyze the service object"
analysis = analyzer.analyze_object(service)
show "🔍 Analysis Results:"
show "  Type: " + analysis["type"]
show "  Methods: " + str([m["name"] for m in analysis["methods"]])
show "  Attributes: " + str([a["name"] for a in analysis["attributes"]])
show "  Memory usage: " + str(analysis["memory_usage"]) + " bytes"

think "Dynamically add new functionality"
def log_method(self, message):
    print("[LOG] " + str(message))

analyzer.modify_object(service, "add_method", method_name="log", method_func=log_method)

think "Test the dynamically added method"
service.log("This method was added dynamically!")

think "Create a proxy with interception"
def before_call(method_name, args, kwargs):
    show "🔔 About to call: " + method_name + " with args: " + str(args)

def after_call(method_name, args, kwargs, result):
    show "✅ Call completed: " + method_name + " -> " + str(result)

def on_error(method_name, args, kwargs, error):
    show "❌ Call failed: " + method_name + " -> " + str(error)

intercept_config = {
    "before_call": before_call,
    "after_call": after_call,
    "on_error": on_error
}

proxy_service = analyzer.create_proxy(service, intercept_config)

think "Test the proxy"
proxy_service.add_item("test item 1")
proxy_service.add_item("test item 2")
items = proxy_service.get_items()
show "📋 Items: " + str(items)

think "Create a mock object"
mock_config = {
    "add_item": function(item): 
        show "🎭 Mock add_item called with: " + str(item)
        return 999
    ,
    "get_items": function():
        return ["mock_item_1", "mock_item_2"]
    ,
    "process_data": "mock_result"
}

mock_service = analyzer.generate_mock(service, mock_config)

think "Test the mock"
result = mock_service.add_item("test")
show "Mock result: " + str(result)

mock_items = mock_service.get_items()
show "Mock items: " + str(mock_items)

mock_service.unknown_method("test")  # Should use default mock behavior

think "Show analysis summary"
summary = analyzer.get_analysis_summary()
show "📊 Reflection Analysis Summary:"
show "  Objects analyzed: " + str(summary["total_objects_analyzed"])
show "  Modifications attempted: " + str(summary["total_modifications"])
show "  Successful modifications: " + str(summary["successful_modifications"])
show "  Failed modifications: " + str(summary["failed_modifications"])

import time
import sys
import inspect
```

### 💡 Learning Checkpoint 4
**🎯 What did we learn?**
- How to generate code dynamically with structured templates
- How to create domain-specific languages for specific problem domains
- How to build API builders that generate complete applications
- How to use reflection for dynamic object analysis and modification
- How to create proxies and mocks for testing and debugging

### 🔄 Progress Update
```
Chapter 10 Progress: [████████░░] 80% Complete
├── ✅ Advanced Object System (3/3 sections) - COMPLETE!
├── ✅ Memory Management (3/3 sections) - COMPLETE!
├── ✅ Error Handling Patterns (3/3 sections) - COMPLETE!
├── ✅ Metaprogramming (3/3 sections) - COMPLETE!
├── ⚡ Performance Optimization (0/3 sections)
└── 🏆 Real-World Application (0/1 project)
```

---
    _endpoints: {}
    _middleware: []
    _validators: {}

    constructor() {
        self._endpoints = {}
        self._middleware = []
        self._validators = {}
    }

    // Generate endpoint methods dynamically
    create_crud_endpoints(resource_name, model_class, validation_rules = {}) {
        base_path = "/" + resource_name.lower()

        // Generate GET collection endpoint
        self.create_endpoint("GET", base_path, func(request) {
            // Dynamic query building
            query_params = request.query_params
            filters = {}

            for param_name in query_params {
                if model_class.has_field(param_name) {
                    filters[param_name] = query_params[param_name]
                }
            }

            results = model_class.find_all(filters)
            return {
                status: 200,
                data: results,
                count: len(results)
            }
        })

        // Generate GET single item endpoint
        self.create_endpoint("GET", base_path + "/:id", func(request) {
            item_id = request.params.id
            item = model_class.find_by_id(item_id)

            if not item {
                return {status: 404, error: resource_name + " not found"}
            }

            return {status: 200, data: item}
        })

        // Generate POST create endpoint
        self.create_endpoint("POST", base_path, func(request) {
            data = request.body

            // Apply validation rules
            validation_errors = self.validate_data(data, validation_rules)
            if len(validation_errors) > 0 {
                return {status: 400, errors: validation_errors}
            }

            new_item = model_class.create(data)
            return {status: 201, data: new_item}
        })

        // Generate PUT update endpoint
        self.create_endpoint("PUT", base_path + "/:id", func(request) {
            item_id = request.params.id
            data = request.body

            existing_item = model_class.find_by_id(item_id)
            if not existing_item {
                return {status: 404, error: resource_name + " not found"}
            }

            validation_errors = self.validate_data(data, validation_rules)
            if len(validation_errors) > 0 {
                return {status: 400, errors: validation_errors}
            }

            updated_item = existing_item.update(data)
            return {status: 200, data: updated_item}
        })

        // Generate DELETE endpoint
        self.create_endpoint("DELETE", base_path + "/:id", func(request) {
            item_id = request.params.id

            existing_item = model_class.find_by_id(item_id)
            if not existing_item {
                return {status: 404, error: resource_name + " not found"}
            }

            existing_item.delete()
            return {status: 204}
        })

        print("Generated CRUD endpoints for " + resource_name)
    }

    create_endpoint(method, path, handler) {
        key = method + " " + path
        self._endpoints[key] = {
            method: method,
            path: path,
            handler: handler,
            middleware: copy(self._middleware)
        }
    }

    // Add middleware to all future endpoints
    use_middleware(middleware_function) {
        self._middleware.append(middleware_function)
    }

    validate_data(data, rules) {
        errors = []

        for field_name in rules {
            rule = rules[field_name]
            value = data.get(field_name)

            if rule.required and (value == null or value == "") {
                errors.append(field_name + " is required")
                continue
            }

            if value != null and rule.validator {
                if not rule.validator(value) {
                    errors.append(field_name + " is invalid")
                }
            }
        }

        return errors
    }

    // Generate OpenAPI documentation
    generate_openapi_spec() {
        paths = {}

        for endpoint_key in self._endpoints {
            endpoint = self._endpoints[endpoint_key]
            method = endpoint.method.lower()
            path = endpoint.path

            if path not in paths {
                paths[path] = {}
            }

            paths[path][method] = {
                summary: "Auto-generated " + method.upper() + " endpoint",
                responses: {
                    "200": {description: "Success"},
                    "400": {description: "Bad Request"},
                    "404": {description: "Not Found"}
                }
            }
        }

        return {
            openapi: "3.0.0",
            info: {
                title: "Generated API",
                version: "1.0.0"
            },
            paths: paths
        }
    }

    // Start the server
    start_server(port = 8080) {
        server = create_http_server(port)

        for endpoint_key in self._endpoints {
            endpoint = self._endpoints[endpoint_key]

            server.register_route(endpoint.method, endpoint.path, func(request) {
                // Execute middleware chain
                for middleware in endpoint.middleware {
                    response = middleware(request)
                    if response {  // Middleware can short-circuit
                        return response
                    }
                }

                // Execute main handler
                return endpoint.handler(request)
            })
        }

        print("API server starting on port " + str(port))
        print("Generated " + str(len(self._endpoints)) + " endpoints")
        server.start()
    }
}

// Usage example: Generate a complete REST API
api = APIGenerator()

// Add authentication middleware
api.use_middleware(func(request) {
    if not request.headers.get("Authorization") {
        return {status: 401, error: "Authentication required"}
    }
    return null  // Continue processing
})

// Add logging middleware
api.use_middleware(func(request) {
    print("API Request: " + request.method + " " + request.path)
    return null
})

// Define a model
class User {
    id: null
    name: ""
    email: ""
    created_at: null

    static find_all(filters = {}) {
        // Database query logic here
        return [User{id: 1, name: "John", email: "john@example.com"}]
    }

    static find_by_id(id) {
        // Database query logic here
        return User{id: id, name: "John", email: "john@example.com"}
    }

    static create(data) {
        // Database insert logic here
        return User{id: 123, name: data.name, email: data.email}
    }

    update(data) {
        // Database update logic here
        for field in data {
            self[field] = data[field]
        }
        return self
    }

    delete() {
        // Database delete logic here
        print("User " + str(self.id) + " deleted")
    }

    static has_field(field_name) {
        return field_name in ["id", "name", "email", "created_at"]
    }
}

// Generate complete CRUD API for users
api.create_crud_endpoints("users", User, {
    name: {required: true, validator: func(value) { return len(value) >= 2 }},
    email: {required: true, validator: func(value) { return "@" in value }}
})

// Generate OpenAPI documentation
openapi_spec = api.generate_openapi_spec()
print("OpenAPI specification generated:")
print(json_encode(openapi_spec, indent: 2))

// Start the server
api.start_server(3000)
```

### Building Domain-Specific Languages

Create powerful DSLs that make complex configuration simple:

```sona
// Configuration DSL builder
class ConfigDSL {
    _config: {}
    _current_section: null
    _validators: {}

    constructor() {
        self._config = {}
        self._current_section = null
        self._validators = {}
    }

    // DSL methods that return self for method chaining
    section(name) {
        self._current_section = name
        if name not in self._config {
            self._config[name] = {}
        }
        return self
    }

    set(key, value) {
        if self._current_section {
            self._config[self._current_section][key] = value
        } else {
            self._config[key] = value
        }
        return self
    }

    database(connection_string) {
        return self.section("database").set("connection_string", connection_string)
    }

    redis(host, port = 6379) {
        return self.section("redis").set("host", host).set("port", port)
    }

    logging(level = "INFO") {
        return self.section("logging").set("level", level)
    }

    when(condition, then_block) {
        if condition {
            then_block(self)
        }
        return self
    }

    validate() {
        errors = []

        // Required sections
        required_sections = ["database", "logging"]
        for section in required_sections {
            if section not in self._config {
                errors.append("Missing required section: " + section)
            }
        }

        // Validate database configuration
        if "database" in self._config {
            db_config = self._config.database
            if not db_config.get("connection_string") {
                errors.append("Database connection_string is required")
            }
        }

        if len(errors) > 0 {
            throw ConfigurationError("Configuration validation failed: " + errors.join(", "))
        }

        return self
    }

    build() {
        self.validate()
        return copy(self._config)
    }
}

// Usage: Natural language-like configuration
environment = "production"
debug_mode = false

config = ConfigDSL()
    .database("postgresql://prod-db:5432/myapp")
    .redis("redis-cluster", 6379)
    .logging("ERROR")
    .section("features")
        .set("enable_caching", true)
        .set("max_upload_size", 10 * 1024 * 1024)
    .when(environment == "development", func(cfg) {
        cfg.logging("DEBUG")
           .section("features")
           .set("enable_debug_toolbar", true)
    })
    .when(debug_mode, func(cfg) {
        cfg.section("debugging")
           .set("profile_requests", true)
           .set("log_sql_queries", true)
    })
    .build()

print("Generated configuration:")
print(json_encode(config, indent: 2))
```

---

## Section 5: Performance Profiling and Optimization

### Built-in Performance Profiling

Sona provides comprehensive tools for understanding your application's performance:

```sona
// Performance profiler and optimizer
class PerformanceProfiler {
    _measurements: {}
    _active_timers: {}
    _memory_snapshots: []
    _enabled: true

    constructor(enabled = true) {
        self._measurements = {}
        self._active_timers = {}
        self._memory_snapshots = []
        self._enabled = enabled
    }

    // Profile a function execution
    profile(operation_name, function_to_profile) {
        if not self._enabled {
            return function_to_profile()
        }

        start_time = current_time_microseconds()
        start_memory = get_memory_usage()

        try {
            result = function_to_profile()

            end_time = current_time_microseconds()
            end_memory = get_memory_usage()

            self.record_measurement(operation_name, {
                duration_microseconds: end_time - start_time,
                memory_used: end_memory - start_memory,
                success: true
            })

            return result

        } catch error {
            end_time = current_time_microseconds()

            self.record_measurement(operation_name, {
                duration_microseconds: end_time - start_time,
                memory_used: 0,
                success: false,
                error: error.message
            })

            throw error
        }
    }

    // Start timing an operation
    start_timer(operation_name) {
        if not self._enabled {
            return
        }

        self._active_timers[operation_name] = {
            start_time: current_time_microseconds(),
            start_memory: get_memory_usage()
        }
    }

    // Stop timing an operation
    end_timer(operation_name, success = true) {
        if not self._enabled or operation_name not in self._active_timers {
            return
        }

        timer = self._active_timers[operation_name]
        end_time = current_time_microseconds()
        end_memory = get_memory_usage()

        self.record_measurement(operation_name, {
            duration_microseconds: end_time - timer.start_time,
            memory_used: end_memory - timer.start_memory,
            success: success
        })

        delete self._active_timers[operation_name]
    }

    record_measurement(operation_name, measurement) {
        if operation_name not in self._measurements {
            self._measurements[operation_name] = []
        }

        measurement.timestamp = current_timestamp()
        self._measurements[operation_name].append(measurement)
    }

    // Get performance statistics
    get_stats(operation_name = null) {
        if operation_name {
            return self.calculate_stats_for_operation(operation_name)
        }

        stats = {}
        for op_name in self._measurements {
            stats[op_name] = self.calculate_stats_for_operation(op_name)
        }
        return stats
    }

    calculate_stats_for_operation(operation_name) {
        if operation_name not in self._measurements {
            return null
        }

        measurements = self._measurements[operation_name]
        durations = []
        memory_usage = []
        success_count = 0

        for measurement in measurements {
            durations.append(measurement.duration_microseconds)
            memory_usage.append(measurement.memory_used)
            if measurement.success {
                success_count += 1
            }
        }

        if len(durations) == 0 {
            return null
        }

        durations.sort()

        return {
            call_count: len(measurements),
            success_rate: success_count / len(measurements),
            duration_stats: {
                min_ms: min(durations) / 1000.0,
                max_ms: max(durations) / 1000.0,
                avg_ms: sum(durations) / len(durations) / 1000.0,
                p50_ms: durations[len(durations) / 2] / 1000.0,
                p95_ms: durations[int(len(durations) * 0.95)] / 1000.0,
                p99_ms: durations[int(len(durations) * 0.99)] / 1000.0
            },
            memory_stats: {
                avg_bytes: sum(memory_usage) / len(memory_usage),
                max_bytes: max(memory_usage),
                total_allocated: sum([m for m in memory_usage if m > 0])
            }
        }
    }

    // Generate performance report
    generate_report() {
        report = "=== Performance Report ===\n\n"

        all_stats = self.get_stats()

        // Sort operations by average duration
        sorted_operations = []
        for op_name in all_stats {
            stats = all_stats[op_name]
            sorted_operations.append({
                name: op_name,
                avg_duration: stats.duration_stats.avg_ms,
                stats: stats
            })
        }

        sorted_operations.sort(func(a, b) { return b.avg_duration - a.avg_duration })

        for op_data in sorted_operations {
            stats = op_data.stats
            report += "Operation: " + op_data.name + "\n"
            report += "  Calls: " + str(stats.call_count) + "\n"
            report += "  Success Rate: " + str(int(stats.success_rate * 100)) + "%\n"
            report += "  Duration (ms):\n"
            report += "    Average: " + str(round(stats.duration_stats.avg_ms, 2)) + "\n"
            report += "    Min: " + str(round(stats.duration_stats.min_ms, 2)) + "\n"
            report += "    Max: " + str(round(stats.duration_stats.max_ms, 2)) + "\n"
            report += "    P95: " + str(round(stats.duration_stats.p95_ms, 2)) + "\n"
            report += "  Memory:\n"
            report += "    Avg Used: " + str(format_bytes(stats.memory_stats.avg_bytes)) + "\n"
            report += "    Max Used: " + str(format_bytes(stats.memory_stats.max_bytes)) + "\n"
            report += "\n"
        }

        return report
    }

    // Clear all measurements
    reset() {
        self._measurements = {}
        self._active_timers = {}
        self._memory_snapshots = []
    }
}

// Example: Profile a complex application
profiler = PerformanceProfiler()

// Simulate a web application with various operations
class WebApplication {
    _database: null
    _cache: null
    _profiler: null

    constructor(profiler) {
        self._profiler = profiler
        self._database = DatabaseConnection()
        self._cache = CacheManager()
    }

    handle_request(request_type, data = {}) {
        operation_name = "handle_" + request_type + "_request"

        return self._profiler.profile(operation_name, func() {
            // Simulate request processing
            if request_type == "user_lookup" {
                return self.lookup_user(data.user_id)
            } else if request_type == "data_processing" {
                return self.process_data(data.payload)
            } else if request_type == "report_generation" {
                return self.generate_report(data.report_type)
            }

            return {error: "Unknown request type"}
        })
    }

    lookup_user(user_id) {
        // Check cache first
        cache_result = self._profiler.profile("cache_lookup", func() {
            return self._cache.get("user_" + str(user_id))
        })

        if cache_result {
            return cache_result
        }

        // Database lookup
        user_data = self._profiler.profile("database_query", func() {
            // Simulate database query
            sleep(10)  // 10ms database latency
            return {id: user_id, name: "User " + str(user_id), email: "user" + str(user_id) + "@example.com"}
        })

        // Cache the result
        self._profiler.profile("cache_store", func() {
            self._cache.set("user_" + str(user_id), user_data, 300)  // 5 minute TTL
        })

        return user_data
    }

    process_data(payload) {
        return self._profiler.profile("data_processing", func() {
            // Simulate CPU-intensive processing
            result = []
            for i in range(1000) {
                result.append(i * i)
            }
            return {processed: len(result), checksum: sum(result)}
        })
    }

    generate_report(report_type) {
        return self._profiler.profile("report_generation", func() {
            // Simulate complex report generation
            sleep(100)  // 100ms processing time
            return {
                report_type: report_type,
                generated_at: current_timestamp(),
                data_points: 1000,
                size_bytes: 50000
            }
        })
    }
}

// Test the application with profiling
app = WebApplication(profiler)

// Simulate various requests
for i in range(100) {
    app.handle_request("user_lookup", {user_id: random_int(1, 50)})
}

for i in range(50) {
    app.handle_request("data_processing", {payload: "test_data"})
}

for i in range(10) {
    app.handle_request("report_generation", {report_type: "monthly"})
}

// Generate and print performance report
print(profiler.generate_report())

// Get specific operation stats
user_lookup_stats = profiler.get_stats("handle_user_lookup_request")
if user_lookup_stats {
    print("User lookup performance:")
    print("  Average response time: " + str(user_lookup_stats.duration_stats.avg_ms) + "ms")
    print("  95th percentile: " + str(user_lookup_stats.duration_stats.p95_ms) + "ms")
    print("  Success rate: " + str(int(user_lookup_stats.success_rate * 100)) + "%")
}
```

---

## Chapter Summary and Next Steps

Congratulations! You've now explored the advanced features that make Sona a powerful language for professional development. Let's recap what we've covered:

### Key Concepts Mastered

1. **Advanced Object System**: You learned how to create sophisticated property descriptors, manage object lifecycles, and implement dynamic behavior

2. **Memory Management**: You understand how to control memory usage, implement custom allocators, and build memory-efficient applications

3. **Error Handling Patterns**: You can now build resilient applications with retry strategies, fallback mechanisms, and comprehensive error reporting

4. **Metaprogramming**: You've seen how to generate code dynamically, create DSLs, and build flexible APIs that adapt to your needs

5. **Performance Optimization**: You know how to profile your applications, identify bottlenecks, and implement optimizations for production systems

### Professional Development Notes

The features in this chapter are what separate amateur code from professional applications. When you master these concepts, you'll be able to:

-   **Build scalable applications** that can handle real-world load and complexity
-   **Write maintainable code** that other developers can understand and extend
-   **Implement robust error handling** that gracefully handles unexpected situations
-   **Optimize performance** based on real data rather than guesswork
-   **Create flexible architectures** that can evolve with changing requirements

### Practice Exercises

To solidify your understanding, try these exercises:

1. **Resource Manager Challenge**: Build a complete resource management system for a game engine, with object pooling, automatic cleanup, and performance monitoring

2. **API Generator Project**: Create a DSL that can generate complete REST APIs from configuration files, including validation, middleware, and documentation

3. **Performance Optimization**: Take an existing application and implement comprehensive profiling, then optimize the slowest operations

4. **Error Recovery System**: Build a fault-tolerant service that can handle various types of failures with appropriate recovery strategies

### Looking Ahead

In the next chapter, we'll explore integration and interoperability - how to connect Sona applications with the broader ecosystem of tools and libraries. You'll learn about working with Python libraries, building extensions, and deploying Sona applications in production environments.

The advanced features you've learned here will be the foundation for building the professional portfolio projects we'll tackle in Part IV of this book.

---

> **André's Final Thoughts**: These advanced features represent years of careful design and implementation. They're not just technical features - they're solutions to real problems I've encountered in my own development work. As you use these features, you'll discover your own patterns and best practices. Don't be afraid to experiment and find approaches that work for your specific use cases.

> Remember, the most important thing isn't to use every advanced feature, but to use the right features for each problem. Start simple, then add complexity only when it provides real value.

**Ready to continue? Let's move on to Chapter 11: Integration and Interoperability!**
