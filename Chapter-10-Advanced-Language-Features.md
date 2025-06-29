# Chapter 10: Advanced Language Features

_Deep Dive into Sona's Object System and Professional Programming Techniques_

---

## Welcome to Advanced Sona Programming

Hey there, and welcome to Part III of our journey! If you've made it this far, you've already built some impressive applications and have a solid foundation in Sona programming. Now we're going to dive deep into the advanced features that make Sona special and will help you build truly professional, high-performance applications.

In this chapter, we'll explore the sophisticated features that distinguish Sona from other languages. We'll look at memory management, advanced error handling patterns, metaprogramming, and performance optimization - all the tools you need to build enterprise-grade applications.

> **André's Personal Note**: These advanced features were some of the most challenging parts of designing Sona. I spent countless nights thinking about how to make powerful features accessible to everyone. The goal was always to give you the power of low-level control with the simplicity of high-level abstractions.

## Learning Objectives

By the end of this chapter, you'll be able to:

-   **Master Sona's Advanced Object System**: Understand property descriptors, metaclass concepts, and dynamic object modification
-   **Implement Custom Memory Management**: Control object lifecycle, implement custom allocation patterns, and optimize memory usage
-   **Create Sophisticated Error Handling**: Build resilient applications with advanced exception hierarchies and recovery patterns
-   **Use Metaprogramming Effectively**: Generate code at runtime, create DSLs, and build flexible APIs
-   **Profile and Optimize Performance**: Identify bottlenecks and implement optimizations for production systems

---

## Section 1: Deep Dive into Sona's Object System

### Understanding Object Lifecycle and Memory Management

Sona provides you with powerful tools to control how objects are created, managed, and destroyed. Let's start with the fundamentals:

```sona
// Advanced object lifecycle management
class ResourceManager {
    _resources: {}
    _cleanup_handlers: []

    constructor(initial_capacity = 100) {
        self._resources = {}
        self._cleanup_handlers = []
        self._capacity = initial_capacity
        print("ResourceManager initialized with capacity: " + str(initial_capacity))
    }

    // Custom property descriptor for tracked resources
    define_property(name, resource_type, cleanup_function) {
        self._cleanup_handlers[name] = cleanup_function

        // Dynamic property creation with custom behavior
        self.define_accessor(name, {
            get: func() {
                if name in self._resources {
                    return self._resources[name]
                } else {
                    return null
                }
            },

            set: func(value) {
                // Cleanup old resource if it exists
                if name in self._resources and self._cleanup_handlers[name] {
                    self._cleanup_handlers[name](self._resources[name])
                }

                // Set new resource
                self._resources[name] = value
                print("Resource '" + name + "' set to: " + str(value))
            }
        })
    }

    // Manual cleanup method
    cleanup() {
        for resource_name in self._resources {
            if self._cleanup_handlers[resource_name] {
                self._cleanup_handlers[resource_name](self._resources[resource_name])
            }
        }
        self._resources = {}
        print("All resources cleaned up")
    }

    // Automatic cleanup when object is destroyed
    destructor() {
        self.cleanup()
        print("ResourceManager destroyed")
    }
}

// Usage example
resource_manager = ResourceManager(50)

// Define a file resource with automatic cleanup
resource_manager.define_property("config_file", "file", func(file_handle) {
    if file_handle {
        file_handle.close()
        print("File handle closed automatically")
    }
})

// Define a network resource with custom cleanup
resource_manager.define_property("api_connection", "connection", func(connection) {
    if connection {
        connection.disconnect()
        print("API connection closed")
    }
})

// Use the resources
resource_manager.config_file = open("config.json")
resource_manager.api_connection = connect_to_api("https://api.example.com")

// Resources will be cleaned up automatically when the manager is destroyed
resource_manager = null  // Triggers cleanup
```

### Advanced Property System

Sona's property system is incredibly flexible. Here's how to create sophisticated property behaviors:

```sona
// Advanced property patterns for professional applications
class SmartConfiguration {
    _config_data: {}
    _validators: {}
    _change_listeners: {}

    constructor() {
        self._config_data = {}
        self._validators = {}
        self._change_listeners = {}
    }

    // Create a validated configuration property
    create_config_property(name, default_value, validator = null, description = "") {
        self._config_data[name] = default_value
        if validator {
            self._validators[name] = validator
        }
        self._change_listeners[name] = []

        self.define_accessor(name, {
            get: func() {
                return self._config_data[name]
            },

            set: func(value) {
                // Validate if validator exists
                if self._validators[name] {
                    validation_result = self._validators[name](value)
                    if not validation_result.is_valid {
                        throw ValidationError("Invalid value for " + name + ": " + validation_result.error)
                    }
                }

                old_value = self._config_data[name]
                self._config_data[name] = value

                // Notify change listeners
                for listener in self._change_listeners[name] {
                    listener(name, old_value, value)
                }

                print("Configuration '" + name + "' changed from " + str(old_value) + " to " + str(value))
            },

            // Property metadata
            metadata: {
                description: description,
                default: default_value,
                has_validator: validator != null
            }
        })
    }

    // Add change listener for a property
    on_change(property_name, listener_function) {
        if property_name in self._change_listeners {
            self._change_listeners[property_name].append(listener_function)
        }
    }

    // Get all property metadata
    get_property_info() {
        info = {}
        for prop_name in self._config_data {
            accessor = self.get_accessor_info(prop_name)
            info[prop_name] = {
                current_value: self._config_data[prop_name],
                metadata: accessor.metadata,
                has_listeners: len(self._change_listeners[prop_name]) > 0
            }
        }
        return info
    }
}

// Create validators
database_port_validator = func(value) {
    if typeof(value) != "number" {
        return {is_valid: false, error: "Port must be a number"}
    }
    if value < 1 or value > 65535 {
        return {is_valid: false, error: "Port must be between 1 and 65535"}
    }
    return {is_valid: true}
}

string_length_validator = func(min_length, max_length) {
    return func(value) {
        if typeof(value) != "string" {
            return {is_valid: false, error: "Value must be a string"}
        }
        if len(value) < min_length or len(value) > max_length {
            return {is_valid: false, error: "Length must be between " + str(min_length) + " and " + str(max_length)}
        }
        return {is_valid: true}
    }
}

// Usage
app_config = SmartConfiguration()

// Create configuration properties with validation
app_config.create_config_property("database_port", 5432, database_port_validator, "PostgreSQL database port")
app_config.create_config_property("app_name", "MyApp", string_length_validator(3, 50), "Application name")
app_config.create_config_property("debug_mode", false, null, "Enable debug logging")

// Add change listeners
app_config.on_change("debug_mode", func(name, old_val, new_val) {
    if new_val {
        enable_debug_logging()
    } else {
        disable_debug_logging()
    }
})

// Use the configuration
print("Current config:", app_config.get_property_info())
app_config.database_port = 3306  // Will validate and notify listeners
app_config.debug_mode = true     // Will trigger debug logging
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

## Section 3: Advanced Error Handling Patterns

### Building Resilient Applications

Professional applications need sophisticated error handling that goes beyond simple try-catch blocks:

```sona
// Advanced error handling framework
class ErrorContext {
    operation: ""
    component: ""
    user_id: null
    session_id: null
    timestamp: 0
    additional_data: {}

    constructor(operation, component = "unknown") {
        self.operation = operation
        self.component = component
        self.timestamp = current_timestamp()
        self.additional_data = {}
    }

    add_context(key, value) {
        self.additional_data[key] = value
        return self  // For method chaining
    }

    to_dict() {
        return {
            operation: self.operation,
            component: self.component,
            user_id: self.user_id,
            session_id: self.session_id,
            timestamp: self.timestamp,
            additional_data: self.additional_data
        }
    }
}

class ErrorRecovery {
    _retry_strategies: {}
    _fallback_handlers: {}
    _error_reporters: []

    constructor() {
        self._retry_strategies = {}
        self._fallback_handlers = {}
        self._error_reporters = []
    }

    // Register a retry strategy for specific error types
    register_retry_strategy(error_type, max_retries, delay_function = null) {
        if not delay_function {
            delay_function = func(attempt) { return attempt * 1000 }  // Linear backoff
        }

        self._retry_strategies[error_type] = {
            max_retries: max_retries,
            delay_function: delay_function
        }
    }

    // Register a fallback handler
    register_fallback(operation_name, fallback_function) {
        self._fallback_handlers[operation_name] = fallback_function
    }

    // Add error reporter (logging, monitoring, etc.)
    add_error_reporter(reporter_function) {
        self._error_reporters.append(reporter_function)
    }

    // Execute operation with automatic error recovery
    execute_with_recovery(operation_function, context, fallback_operation = null) {
        last_error = null

        for attempt in range(5) {  // Max 5 attempts total
            try {
                result = operation_function()

                // Success - reset any circuit breaker state
                self.record_success(context.operation)
                return result

            } catch error {
                last_error = error
                error_type = typeof(error)

                // Report the error
                self.report_error(error, context, attempt)

                // Check if we should retry
                if error_type in self._retry_strategies {
                    strategy = self._retry_strategies[error_type]

                    if attempt < strategy.max_retries {
                        delay = strategy.delay_function(attempt + 1)
                        print("Retrying operation '" + context.operation + "' in " + str(delay) + "ms (attempt " + str(attempt + 2) + ")")
                        sleep(delay)
                        continue
                    }
                }

                // No more retries, try fallback
                break
            }
        }

        // Try fallback operation
        if fallback_operation {
            try {
                print("Executing fallback for operation: " + context.operation)
                return fallback_operation()
            } catch fallback_error {
                self.report_error(fallback_error, context.add_context("fallback_attempted", true), 0)
            }
        }

        // Try registered fallback handler
        if context.operation in self._fallback_handlers {
            try {
                print("Executing registered fallback handler for: " + context.operation)
                return self._fallback_handlers[context.operation](last_error, context)
            } catch handler_error {
                self.report_error(handler_error, context.add_context("fallback_handler_failed", true), 0)
            }
        }

        // All recovery options exhausted
        throw RecoveryFailedError("All recovery options exhausted for operation: " + context.operation, last_error)
    }

    report_error(error, context, attempt) {
        error_report = {
            error: error,
            context: context.to_dict(),
            attempt: attempt,
            timestamp: current_timestamp()
        }

        // Send to all registered reporters
        for reporter in self._error_reporters {
            try {
                reporter(error_report)
            } catch reporter_error {
                print("Error reporter failed:", reporter_error)
            }
        }
    }

    record_success(operation) {
        // Reset circuit breaker state, clear error counts, etc.
        print("Operation '" + operation + "' completed successfully")
    }
}

// Example usage: Database operations with automatic recovery
class DatabaseService {
    _connection: null
    _error_recovery: null

    constructor(connection_string) {
        self._error_recovery = ErrorRecovery()

        // Configure retry strategies
        self._error_recovery.register_retry_strategy("ConnectionError", 3, func(attempt) {
            return attempt * 2000  // Exponential backoff: 2s, 4s, 6s
        })

        self._error_recovery.register_retry_strategy("TimeoutError", 2, func(attempt) {
            return 1000  // Fixed 1s delay
        })

        // Register fallback handlers
        self._error_recovery.register_fallback("get_user", func(error, context) {
            // Return cached user data if available
            return get_cached_user(context.additional_data.user_id)
        })

        // Add error reporting
        self._error_recovery.add_error_reporter(func(error_report) {
            log_error("Database Error", error_report)
            send_to_monitoring_service(error_report)
        })

        self._connection = connect_to_database(connection_string)
    }

    get_user(user_id) {
        context = ErrorContext("get_user", "database_service")
            .add_context("user_id", user_id)
            .add_context("connection_id", self._connection.id)

        operation = func() {
            if not self._connection.is_connected() {
                throw ConnectionError("Database connection lost")
            }

            result = self._connection.query("SELECT * FROM users WHERE id = ?", [user_id])
            if not result {
                throw DataNotFoundError("User not found: " + str(user_id))
            }

            return result[0]
        }

        fallback = func() {
            // Try read replica as fallback
            replica_connection = get_read_replica_connection()
            return replica_connection.query("SELECT * FROM users WHERE id = ?", [user_id])[0]
        }

        return self._error_recovery.execute_with_recovery(operation, context, fallback)
    }

    update_user(user_id, updates) {
        context = ErrorContext("update_user", "database_service")
            .add_context("user_id", user_id)
            .add_context("updates", updates)

        operation = func() {
            if not self._connection.is_connected() {
                self._connection.reconnect()
            }

            return self._connection.execute("UPDATE users SET ... WHERE id = ?", [user_id] + updates)
        }

        return self._error_recovery.execute_with_recovery(operation, context)
    }
}

// Usage
db_service = DatabaseService("postgresql://localhost:5432/myapp")

try {
    user = db_service.get_user(123)
    print("Retrieved user:", user.name)
} catch RecoveryFailedError as e {
    print("Could not retrieve user after all recovery attempts:", e.message)
    // Handle final failure appropriately
}
```

---

## Section 4: Metaprogramming and Code Generation

### Dynamic Code Generation

Sona's metaprogramming capabilities allow you to generate code at runtime, create domain-specific languages, and build flexible APIs:

```sona
// Dynamic API generator
class APIGenerator {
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
