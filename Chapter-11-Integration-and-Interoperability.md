# Chapter 11: Integration and Interoperability

_Building Bridges: Connecting Sona Applications with the Wider Software Ecosystem_

---

## Andre's Integration Philosophy

_"No application is an island. In my years building software, I've learned that the most successful applications are those that play well with others. When I designed Sona, I made sure it could seamlessly integrate with existing systems, APIs, databases, and tools. This chapter is about making your Sona applications citizens of the larger software world."_

### Why Integration Matters

```
The Modern Application Ecosystem
┌─────────────────────────────────────────────────────────────┐
│                    Your Sona Application                    │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   REST APIs  │  │  Databases   │  │  File Systems│     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Message    │  │   Cloud      │  │   Legacy     │     │
│  │   Queues     │  │   Services   │  │   Systems    │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

## Learning Objectives

By the end of this chapter, you will:

- [ ] Build robust REST API clients and servers in Sona
- [ ] Integrate with multiple database systems (SQL and NoSQL)
- [ ] Handle authentication and authorization patterns
- [ ] Implement real-time communication (WebSockets, Server-Sent Events)
- [ ] Create data pipelines and ETL processes
- [ ] Build microservices architectures
- [ ] Implement event-driven systems
- [ ] Handle cross-platform compatibility issues

---

## Section 1: RESTful API Development and Consumption

### Building Professional API Clients

```sona
// Professional API client with comprehensive error handling
class APIClient {
    base_url: string
    headers: {}
    retry_config: {}
    rate_limiter: RateLimiter

    constructor(base_url, api_key = null, options = {}) {
        self.base_url = base_url.rstrip("/")
        self.headers = {
            "Content-Type": "application/json",
            "User-Agent": "SonaApp/1.0"
        }

        if api_key {
            self.headers["Authorization"] = "Bearer " + api_key
        }

        // Advanced configuration
        self.retry_config = {
            "max_retries": options.get("max_retries", 3),
            "backoff_factor": options.get("backoff_factor", 1.5),
            "retry_status_codes": [429, 500, 502, 503, 504]
        }

        self.timeout = options.get("timeout", 30.0)
        self.rate_limiter = RateLimiter(
            requests_per_second: options.get("rate_limit", 10)
        )
    }

    // Generic request method with comprehensive error handling
    async request(method, endpoint, data = null, params = null) {
        let full_url = self.base_url + "/" + endpoint.lstrip("/")
        let attempt = 0

        while attempt <= self.retry_config.max_retries {
            try {
                // Rate limiting
                await self.rate_limiter.acquire()

                // Prepare request
                let request_config = {
                    "method": method.upper(),
                    "url": full_url,
                    "headers": self.headers,
                    "timeout": self.timeout
                }

                if params {
                    request_config["params"] = params
                }

                if data and method.upper() in ["POST", "PUT", "PATCH"] {
                    request_config["json"] = data
                }

                print(f"API Request: {method.upper()} {full_url}")

                let response = await http.request(request_config)

                // Handle different response types
                if response.status_code >= 200 and response.status_code < 300 {
                    return self._process_success_response(response)
                } else if response.status_code in self.retry_config.retry_status_codes {
                    throw APIRetryableError(
                        f"HTTP {response.status_code}: {response.reason}",
                        response.status_code,
                        response.text
                    )
                } else {
                    throw APIError(
                        f"HTTP {response.status_code}: {response.reason}",
                        response.status_code,
                        response.text
                    )
                }

            } catch (error) {
                attempt += 1

                if error instanceof APIRetryableError and attempt <= self.retry_config.max_retries {
                    let wait_time = self.retry_config.backoff_factor ** attempt
                    print(f"Request failed, retrying in {wait_time}s... (attempt {attempt})")
                    await sleep(wait_time)
                    continue
                } else {
                    // Log error for monitoring
                    log_error("api_request_failed", {
                        "url": full_url,
                        "method": method,
                        "attempt": attempt,
                        "error": error.message
                    })
                    throw error
                }
            }
        }
    }

    _process_success_response(response) {
        let content_type = response.headers.get("content-type", "")

        if "application/json" in content_type {
            try {
                return {
                    "data": response.json(),
                    "status": response.status_code,
                    "headers": response.headers
                }
            } catch (json_error) {
                return {
                    "data": response.text,
                    "status": response.status_code,
                    "headers": response.headers
                }
            }
        }

        return {
            "data": response.text,
            "status": response.status_code,
            "headers": response.headers
        }
    }

    // Convenience methods
    async get(endpoint, params = null) {
        return await self.request("GET", endpoint, null, params)
    }

    async post(endpoint, data) {
        return await self.request("POST", endpoint, data)
    }

    async put(endpoint, data) {
        return await self.request("PUT", endpoint, data)
    }

    async delete(endpoint) {
        return await self.request("DELETE", endpoint)
    }
}

// Custom exception classes for API errors
class APIError extends Error {
    constructor(message, status_code, response_body) {
        super(message)
        self.status_code = status_code
        self.response_body = response_body
        self.name = "APIError"
    }
}

class APIRetryableError extends APIError {
    constructor(message, status_code, response_body) {
        super(message, status_code, response_body)
        self.name = "APIRetryableError"
    }
}

// Rate limiter implementation
class RateLimiter {
    constructor(requests_per_second) {
        self.requests_per_second = requests_per_second
        self.min_interval = 1.0 / requests_per_second
        self.last_request_time = 0
    }

    async acquire() {
        let now = time.now()
        let time_since_last = now - self.last_request_time

        if time_since_last < self.min_interval {
            let wait_time = self.min_interval - time_since_last
            await sleep(wait_time)
        }

        self.last_request_time = time.now()
    }
}
```

### Building Production-Ready API Servers

```sona
// Professional REST API server with middleware pipeline
class SonaAPIServer {
    routes: {}
    middleware_stack: []
    error_handlers: {}

    constructor(port = 8000, host = "localhost") {
        self.port = port
        self.host = host
        self.routes = {}
        self.middleware_stack = []
        self.error_handlers = {}

        // Add default middleware
        self.use(CORSMiddleware())
        self.use(LoggingMiddleware())
        self.use(AuthenticationMiddleware())
        self.use(RateLimitingMiddleware())
    }

    // Middleware registration
    use(middleware) {
        self.middleware_stack.append(middleware)
    }

    // Route registration with HTTP methods
    get(path, handler, middleware = []) {
        self.add_route("GET", path, handler, middleware)
    }

    post(path, handler, middleware = []) {
        self.add_route("POST", path, handler, middleware)
    }

    put(path, handler, middleware = []) {
        self.add_route("PUT", path, handler, middleware)
    }

    delete(path, handler, middleware = []) {
        self.add_route("DELETE", path, handler, middleware)
    }

    add_route(method, path, handler, middleware = []) {
        let route_key = method + ":" + path
        self.routes[route_key] = {
            "handler": handler,
            "middleware": middleware,
            "path_params": extract_path_params(path)
        }
        print(f"Route registered: {method} {path}")
    }

    // Main request processing pipeline
    async handle_request(request) {
        let context = RequestContext(request)

        try {
            // Execute global middleware stack
            for middleware in self.middleware_stack {
                context = await middleware.process(context)
                if context.response {
                    return context.response  // Short-circuit if middleware sends response
                }
            }

            // Route matching and execution
            let route = self.match_route(context.request.method, context.request.path)
            if not route {
                return self.create_error_response(404, "Not Found")
            }

            // Execute route-specific middleware
            for middleware in route.middleware {
                context = await middleware.process(context)
                if context.response {
                    return context.response
                }
            }

            // Execute route handler
            context.path_params = route.path_params
            let response = await route.handler(context)

            return self.format_response(response)

        } catch (error) {
            return await self.handle_error(error, context)
        }
    }

    match_route(method, path) {
        let route_key = method + ":" + path

        // Exact match first
        if route_key in self.routes {
            return self.routes[route_key]
        }

        // Pattern matching for parameterized routes
        for route_pattern in self.routes {
            if route_pattern.startswith(method + ":") {
                let pattern_path = route_pattern.split(":", 1)[1]
                let match_result = match_path_pattern(pattern_path, path)
                if match_result.matches {
                    let route = self.routes[route_pattern]
                    route.path_params = match_result.params
                    return route
                }
            }
        }

        return null
    }

    async handle_error(error, context) {
        let error_type = error.constructor.name

        if error_type in self.error_handlers {
            return await self.error_handlers[error_type](error, context)
        }

        // Default error handling
        log_error("unhandled_api_error", {
            "error": error.message,
            "request_id": context.request_id,
            "path": context.request.path,
            "method": context.request.method
        })

        if error instanceof ValidationError {
            return self.create_error_response(400, "Validation Error", {
                "details": error.details
            })
        } else if error instanceof AuthenticationError {
            return self.create_error_response(401, "Authentication Required")
        } else if error instanceof AuthorizationError {
            return self.create_error_response(403, "Access Denied")
        } else {
            return self.create_error_response(500, "Internal Server Error", {
                "error_id": generate_error_id()
            })
        }
    }

    create_error_response(status_code, message, details = null) {
        let response_body = {
            "error": true,
            "message": message,
            "status_code": status_code,
            "timestamp": time.iso_now()
        }

        if details {
            response_body["details"] = details
        }

        return {
            "status_code": status_code,
            "headers": {"Content-Type": "application/json"},
            "body": json.stringify(response_body)
        }
    }

    format_response(response) {
        if typeof(response) == "object" and "status_code" in response {
            return response  // Already formatted
        }

        return {
            "status_code": 200,
            "headers": {"Content-Type": "application/json"},
            "body": json.stringify(response)
        }
    }

    async start() {
        print(f"Starting Sona API Server on {self.host}:{self.port}")
        let server = http.create_server(self.handle_request)
        await server.listen(self.port, self.host)
    }
}

// Request context for passing data through middleware pipeline
class RequestContext {
    constructor(request) {
        self.request = request
        self.response = null
        self.user = null
        self.path_params = {}
        self.request_id = generate_request_id()
        self.start_time = time.now()
        self.metadata = {}
    }
}
```

### Professional Middleware Examples

```sona
// CORS middleware for cross-origin requests
class CORSMiddleware {
    constructor(options = {}) {
        self.allowed_origins = options.get("origins", ["*"])
        self.allowed_methods = options.get("methods", ["GET", "POST", "PUT", "DELETE", "OPTIONS"])
        self.allowed_headers = options.get("headers", ["Content-Type", "Authorization"])
        self.max_age = options.get("max_age", 86400)  // 24 hours
    }

    async process(context) {
        let request = context.request
        let origin = request.headers.get("Origin")

        // Handle preflight requests
        if request.method == "OPTIONS" {
            context.response = {
                "status_code": 200,
                "headers": {
                    "Access-Control-Allow-Origin": self.get_allowed_origin(origin),
                    "Access-Control-Allow-Methods": self.allowed_methods.join(", "),
                    "Access-Control-Allow-Headers": self.allowed_headers.join(", "),
                    "Access-Control-Max-Age": str(self.max_age)
                },
                "body": ""
            }
            return context
        }

        // Add CORS headers to regular requests
        if not context.response {
            context.metadata["cors_headers"] = {
                "Access-Control-Allow-Origin": self.get_allowed_origin(origin)
            }
        }

        return context
    }

    get_allowed_origin(origin) {
        if "*" in self.allowed_origins {
            return "*"
        } else if origin in self.allowed_origins {
            return origin
        } else {
            return "null"
        }
    }
}

// Authentication middleware with JWT support
class AuthenticationMiddleware {
    constructor() {
        self.jwt_secret = os.env.get("JWT_SECRET", "your-secret-key")
        self.excluded_paths = ["/login", "/register", "/health"]
    }

    async process(context) {
        let request = context.request

        // Skip authentication for excluded paths
        if request.path in self.excluded_paths {
            return context
        }

        let auth_header = request.headers.get("Authorization")
        if not auth_header or not auth_header.startswith("Bearer ") {
            throw AuthenticationError("Missing or invalid authorization header")
        }

        let token = auth_header.split(" ")[1]

        try {
            let decoded = jwt.decode(token, self.jwt_secret)
            context.user = {
                "id": decoded.user_id,
                "email": decoded.email,
                "roles": decoded.roles or []
            }

            print(f"Authenticated user: {context.user.email}")
            return context

        } catch (jwt_error) {
            throw AuthenticationError("Invalid or expired token")
        }
    }
}

// Rate limiting middleware
class RateLimitingMiddleware {
    constructor(requests_per_minute = 60) {
        self.requests_per_minute = requests_per_minute
        self.request_counts = {}  // In production, use Redis or similar
        self.window_size = 60  // 1 minute in seconds
    }

    async process(context) {
        let client_ip = context.request.remote_addr
        let current_time = time.now()
        let window_start = current_time - self.window_size

        // Clean old entries
        self.cleanup_old_entries(window_start)

        // Initialize or get current count
        if client_ip not in self.request_counts {
            self.request_counts[client_ip] = []
        }

        let client_requests = self.request_counts[client_ip]

        // Filter requests within current window
        client_requests = client_requests.filter(timestamp => timestamp > window_start)

        if client_requests.length >= self.requests_per_minute {
            let reset_time = client_requests[0] + self.window_size

            context.response = {
                "status_code": 429,
                "headers": {
                    "X-RateLimit-Limit": str(self.requests_per_minute),
                    "X-RateLimit-Remaining": "0",
                    "X-RateLimit-Reset": str(reset_time),
                    "Retry-After": str(reset_time - current_time)
                },
                "body": json.stringify({
                    "error": "Rate limit exceeded",
                    "message": f"Maximum {self.requests_per_minute} requests per minute allowed"
                })
            }
            return context
        }

        // Add current request
        client_requests.append(current_time)
        self.request_counts[client_ip] = client_requests

        // Add rate limit headers
        let remaining = self.requests_per_minute - client_requests.length
        context.metadata["rate_limit_headers"] = {
            "X-RateLimit-Limit": str(self.requests_per_minute),
            "X-RateLimit-Remaining": str(remaining)
        }

        return context
    }

    cleanup_old_entries(cutoff_time) {
        for ip in self.request_counts {
            self.request_counts[ip] = self.request_counts[ip].filter(
                timestamp => timestamp > cutoff_time
            )
        }
    }
}
```

---

## Section 2: Database Integration Patterns

### Multi-Database Connection Manager

```sona
// Professional database connection manager supporting multiple databases
class DatabaseManager {
    connections: {}
    connection_pools: {}

    constructor() {
        self.connections = {}
        self.connection_pools = {}
    }

    // Register database connections
    register_connection(name, connection_config) {
        let db_type = connection_config.get("type", "postgresql")

        if db_type == "postgresql" {
            self.connections[name] = PostgreSQLConnection(connection_config)
        } else if db_type == "mysql" {
            self.connections[name] = MySQLConnection(connection_config)
        } else if db_type == "mongodb" {
            self.connections[name] = MongoDBConnection(connection_config)
        } else if db_type == "redis" {
            self.connections[name] = RedisConnection(connection_config)
        } else {
            throw UnsupportedDatabaseError(f"Database type '{db_type}' not supported")
        }

        print(f"Registered {db_type} connection: {name}")
    }

    // Get connection by name
    get_connection(name = "default") {
        if name not in self.connections {
            throw ConnectionError(f"No connection registered with name: {name}")
        }

        return self.connections[name]
    }

    // Execute query with automatic connection management
    async execute_query(query, params = [], connection_name = "default") {
        let connection = self.get_connection(connection_name)

        try {
            await connection.connect()
            let result = await connection.execute(query, params)
            return result
        } catch (error) {
            log_error("database_query_failed", {
                "query": query,
                "connection": connection_name,
                "error": error.message
            })
            throw error
        } finally {
            await connection.disconnect()
        }
    }

    // Transaction support
    async with_transaction(connection_name, callback) {
        let connection = self.get_connection(connection_name)

        try {
            await connection.connect()
            await connection.begin_transaction()

            let result = await callback(connection)

            await connection.commit()
            return result

        } catch (error) {
            await connection.rollback()
            log_error("transaction_failed", {
                "connection": connection_name,
                "error": error.message
            })
            throw error
        } finally {
            await connection.disconnect()
        }
    }
}

// PostgreSQL connection implementation
class PostgreSQLConnection {
    constructor(config) {
        self.host = config.get("host", "localhost")
        self.port = config.get("port", 5432)
        self.database = config.get("database")
        self.username = config.get("username")
        self.password = config.get("password")
        self.ssl_mode = config.get("ssl_mode", "prefer")
        self.connection_timeout = config.get("timeout", 30)

        self.connection = null
    }

    async connect() {
        if self.connection and self.connection.is_connected() {
            return  // Already connected
        }

        let connection_string = f"postgresql://{self.username}:{self.password}@{self.host}:{self.port}/{self.database}?sslmode={self.ssl_mode}"

        try {
            self.connection = await postgresql.connect(
                connection_string,
                timeout: self.connection_timeout
            )
            print(f"Connected to PostgreSQL database: {self.database}")
        } catch (error) {
            throw ConnectionError(f"Failed to connect to PostgreSQL: {error.message}")
        }
    }

    async execute(query, params = []) {
        if not self.connection {
            throw ConnectionError("Not connected to database")
        }

        let start_time = time.now()

        try {
            let result = await self.connection.execute(query, params)
            let execution_time = time.now() - start_time

            log_query_performance({
                "query": query,
                "execution_time": execution_time,
                "rows_affected": result.row_count
            })

            return {
                "rows": result.rows,
                "row_count": result.row_count,
                "columns": result.columns,
                "execution_time": execution_time
            }

        } catch (error) {
            throw DatabaseError(f"Query execution failed: {error.message}")
        }
    }

    async begin_transaction() {
        await self.execute("BEGIN")
    }

    async commit() {
        await self.execute("COMMIT")
    }

    async rollback() {
        await self.execute("ROLLBACK")
    }

    async disconnect() {
        if self.connection {
            await self.connection.close()
            self.connection = null
            print("Disconnected from PostgreSQL")
        }
    }
}
```

### Advanced ORM Pattern Implementation

```sona
// Professional ORM with relationship management
class SonaORM {
    models: {}
    connections: {}

    constructor(database_manager) {
        self.database_manager = database_manager
        self.models = {}
    }

    // Model registration
    register_model(model_class) {
        let table_name = model_class.table_name or model_class.name.lower()
        self.models[table_name] = model_class

        // Add ORM methods to model
        model_class.prototype.save = self.save_instance
        model_class.prototype.delete = self.delete_instance
        model_class.objects = ModelManager(model_class, self)

        print(f"Registered model: {model_class.name}")
    }

    // Instance save method
    async save_instance(instance) {
        let model_class = instance.constructor
        let table_name = model_class.table_name or model_class.name.lower()

        if instance.id {
            // Update existing record
            let update_fields = []
            let values = []

            for field_name in model_class.fields {
                if field_name != "id" and field_name in instance {
                    update_fields.append(f"{field_name} = $")
                    values.append(instance[field_name])
                }
            }

            values.append(instance.id)
            let query = f"UPDATE {table_name} SET {update_fields.join(', ')} WHERE id = $"

            await self.database_manager.execute_query(query, values)

        } else {
            // Insert new record
            let field_names = []
            let placeholders = []
            let values = []

            for field_name in model_class.fields {
                if field_name != "id" and field_name in instance {
                    field_names.append(field_name)
                    placeholders.append("$")
                    values.append(instance[field_name])
                }
            }

            let query = f"INSERT INTO {table_name} ({field_names.join(', ')}) VALUES ({placeholders.join(', ')}) RETURNING id"
            let result = await self.database_manager.execute_query(query, values)

            instance.id = result.rows[0]["id"]
        }

        return instance
    }

    // Instance delete method
    async delete_instance(instance) {
        let model_class = instance.constructor
        let table_name = model_class.table_name or model_class.name.lower()

        if not instance.id {
            throw ValueError("Cannot delete unsaved instance")
        }

        let query = f"DELETE FROM {table_name} WHERE id = $"
        await self.database_manager.execute_query(query, [instance.id])

        instance.id = null
    }
}

// Model manager for query operations
class ModelManager {
    constructor(model_class, orm) {
        self.model_class = model_class
        self.orm = orm
        self.table_name = model_class.table_name or model_class.name.lower()
    }

    // Query builder methods
    async all() {
        let query = f"SELECT * FROM {self.table_name}"
        let result = await self.orm.database_manager.execute_query(query)

        return result.rows.map(row => self.create_instance(row))
    }

    async filter(conditions) {
        let where_clause = []
        let values = []
        let param_count = 0

        for field_name in conditions {
            param_count += 1
            where_clause.append(f"{field_name} = ${param_count}")
            values.append(conditions[field_name])
        }

        let query = f"SELECT * FROM {self.table_name} WHERE {where_clause.join(' AND ')}"
        let result = await self.orm.database_manager.execute_query(query, values)

        return result.rows.map(row => self.create_instance(row))
    }

    async get(conditions) {
        let results = await self.filter(conditions)

        if results.length == 0 {
            throw DoesNotExistError(f"{self.model_class.name} matching conditions not found")
        } else if results.length > 1 {
            throw MultipleObjectsReturnedError(f"Multiple {self.model_class.name} objects returned")
        }

        return results[0]
    }

    async create(data) {
        let instance = self.model_class(data)
        return await instance.save()
    }

    create_instance(row_data) {
        let instance = self.model_class()
        for field_name in row_data {
            instance[field_name] = row_data[field_name]
        }
        return instance
    }
}

// Example model definition
class User {
    static table_name = "users"
    static fields = ["id", "username", "email", "password_hash", "created_at", "updated_at"]

    constructor(data = {}) {
        self.id = data.get("id")
        self.username = data.get("username")
        self.email = data.get("email")
        self.password_hash = data.get("password_hash")
        self.created_at = data.get("created_at", time.iso_now())
        self.updated_at = data.get("updated_at", time.iso_now())
    }

    // Model methods
    async set_password(plain_password) {
        self.password_hash = await hash_password(plain_password)
        self.updated_at = time.iso_now()
    }

    async verify_password(plain_password) {
        return await verify_password(plain_password, self.password_hash)
    }

    to_dict() {
        return {
            "id": self.id,
            "username": self.username,
            "email": self.email,
            "created_at": self.created_at,
            "updated_at": self.updated_at
        }
    }
}
```

---

## Section 3: Real-Time Communication Patterns

### WebSocket Integration

```sona
// Professional WebSocket server with room management
class WebSocketManager {
    connections: {}
    rooms: {}
    message_handlers: {}

    constructor() {
        self.connections = {}
        self.rooms = {}
        self.message_handlers = {}

        // Register default handlers
        self.register_handler("join_room", self.handle_join_room)
        self.register_handler("leave_room", self.handle_leave_room)
        self.register_handler("ping", self.handle_ping)
    }

    register_handler(message_type, handler) {
        self.message_handlers[message_type] = handler
        print(f"Registered WebSocket handler: {message_type}")
    }

    async handle_connection(websocket, request) {
        let connection_id = generate_connection_id()
        let user_id = self.extract_user_id(request)  // From auth token

        let connection = {
            "id": connection_id,
            "websocket": websocket,
            "user_id": user_id,
            "rooms": [],
            "last_ping": time.now(),
            "metadata": {}
        }

        self.connections[connection_id] = connection

        print(f"WebSocket connected: {connection_id} (user: {user_id})")

        try {
            await self.send_message(connection_id, {
                "type": "connection_established",
                "connection_id": connection_id,
                "timestamp": time.iso_now()
            })

            // Message handling loop
            async for message in websocket {
                try {
                    let parsed_message = json.parse(message)
                    await self.handle_message(connection_id, parsed_message)
                } catch (parse_error) {
                    await self.send_error(connection_id, "INVALID_MESSAGE", "Failed to parse message")
                }
            }

        } catch (connection_error) {
            print(f"WebSocket connection error: {connection_error.message}")
        } finally {
            await self.handle_disconnection(connection_id)
        }
    }

    async handle_message(connection_id, message) {
        let connection = self.connections[connection_id]
        let message_type = message.get("type")

        if message_type not in self.message_handlers {
            await self.send_error(connection_id, "UNKNOWN_MESSAGE_TYPE", f"Unknown message type: {message_type}")
            return
        }

        try {
            await self.message_handlers[message_type](connection, message)
        } catch (handler_error) {
            log_error("websocket_handler_error", {
                "connection_id": connection_id,
                "message_type": message_type,
                "error": handler_error.message
            })

            await self.send_error(connection_id, "HANDLER_ERROR", "Failed to process message")
        }
    }

    async handle_join_room(connection, message) {
        let room_name = message.get("room")
        if not room_name {
            await self.send_error(connection.id, "MISSING_ROOM", "Room name is required")
            return
        }

        // Initialize room if it doesn't exist
        if room_name not in self.rooms {
            self.rooms[room_name] = {
                "name": room_name,
                "connections": [],
                "created_at": time.iso_now(),
                "metadata": {}
            }
        }

        // Add connection to room
        if connection.id not in self.rooms[room_name].connections {
            self.rooms[room_name].connections.append(connection.id)
            connection.rooms.append(room_name)
        }

        await self.send_message(connection.id, {
            "type": "room_joined",
            "room": room_name,
            "timestamp": time.iso_now()
        })

        // Notify other room members
        await self.broadcast_to_room(room_name, {
            "type": "user_joined_room",
            "user_id": connection.user_id,
            "room": room_name,
            "timestamp": time.iso_now()
        }, exclude_connection: connection.id)

        print(f"Connection {connection.id} joined room: {room_name}")
    }

    async handle_leave_room(connection, message) {
        let room_name = message.get("room")

        if room_name in self.rooms and connection.id in self.rooms[room_name].connections {
            self.rooms[room_name].connections.remove(connection.id)
            connection.rooms.remove(room_name)

            await self.send_message(connection.id, {
                "type": "room_left",
                "room": room_name,
                "timestamp": time.iso_now()
            })

            // Notify other room members
            await self.broadcast_to_room(room_name, {
                "type": "user_left_room",
                "user_id": connection.user_id,
                "room": room_name,
                "timestamp": time.iso_now()
            })

            // Clean up empty rooms
            if self.rooms[room_name].connections.length == 0 {
                delete self.rooms[room_name]
                print(f"Cleaned up empty room: {room_name}")
            }
        }
    }

    async handle_ping(connection, message) {
        connection.last_ping = time.now()
        await self.send_message(connection.id, {
            "type": "pong",
            "timestamp": time.iso_now()
        })
    }

    async send_message(connection_id, message) {
        if connection_id not in self.connections {
            return false
        }

        let connection = self.connections[connection_id]

        try {
            await connection.websocket.send(json.stringify(message))
            return true
        } catch (send_error) {
            print(f"Failed to send message to {connection_id}: {send_error.message}")
            await self.handle_disconnection(connection_id)
            return false
        }
    }

    async broadcast_to_room(room_name, message, exclude_connection = null) {
        if room_name not in self.rooms {
            return
        }

        let room = self.rooms[room_name]
        let successful_sends = 0

        for connection_id in room.connections {
            if connection_id != exclude_connection {
                let success = await self.send_message(connection_id, message)
                if success {
                    successful_sends += 1
                }
            }
        }

        print(f"Broadcasted message to {successful_sends} connections in room: {room_name}")
    }

    async send_error(connection_id, error_code, error_message) {
        await self.send_message(connection_id, {
            "type": "error",
            "error_code": error_code,
            "message": error_message,
            "timestamp": time.iso_now()
        })
    }

    async handle_disconnection(connection_id) {
        if connection_id not in self.connections {
            return
        }

        let connection = self.connections[connection_id]

        // Remove from all rooms
        for room_name in connection.rooms {
            if room_name in self.rooms {
                self.rooms[room_name].connections.remove(connection_id)

                # Notify room members
                await self.broadcast_to_room(room_name, {
                    "type": "user_disconnected",
                    "user_id": connection.user_id,
                    "room": room_name,
                    "timestamp": time.iso_now()
                })

                # Clean up empty rooms
                if self.rooms[room_name].connections.length == 0 {
                    delete self.rooms[room_name]
                }
            }
        }

        delete self.connections[connection_id]
        print(f"WebSocket disconnected: {connection_id}")
    }

    extract_user_id(request) {
        // Extract user ID from JWT token in query parameters or headers
        let token = request.query_params.get("token") or request.headers.get("Authorization")

        if token {
            try {
                let decoded = jwt.decode(token.replace("Bearer ", ""), JWT_SECRET)
                return decoded.user_id
            } catch (jwt_error) {
                return "anonymous"
            }
        }

        return "anonymous"
    }
}
```

---

## Section 4: Microservices Architecture

### Service Discovery and Communication

```sona
// Service registry for microservices architecture
class ServiceRegistry {
    services: {}
    health_checks: {}
    load_balancers: {}

    constructor() {
        self.services = {}
        self.health_checks = {}
        self.load_balancers = {}

        // Start background health checking
        self.start_health_monitoring()
    }

    register_service(service_name, instances, health_check_config = {}) {
        self.services[service_name] = []

        for instance in instances {
            let service_instance = {
                "id": generate_service_id(),
                "name": service_name,
                "host": instance.host,
                "port": instance.port,
                "metadata": instance.get("metadata", {}),
                "status": "healthy",
                "last_health_check": time.now(),
                "registration_time": time.now()
            }

            self.services[service_name].append(service_instance)
        }

        // Configure health checks
        self.health_checks[service_name] = {
            "endpoint": health_check_config.get("endpoint", "/health"),
            "interval": health_check_config.get("interval", 30),
            "timeout": health_check_config.get("timeout", 5),
            "retries": health_check_config.get("retries", 3)
        }

        // Configure load balancer
        let lb_strategy = health_check_config.get("load_balancing", "round_robin")
        self.load_balancers[service_name] = self.create_load_balancer(lb_strategy)

        print(f"Registered service: {service_name} with {instances.length} instances")
    }

    discover_service(service_name) {
        if service_name not in self.services {
            throw ServiceNotFoundError(f"Service '{service_name}' not found in registry")
        }

        let healthy_instances = self.services[service_name].filter(
            instance => instance.status == "healthy"
        )

        if healthy_instances.length == 0 {
            throw ServiceUnavailableError(f"No healthy instances available for service '{service_name}'")
        }

        // Use load balancer to select instance
        let selected_instance = self.load_balancers[service_name].select_instance(healthy_instances)

        return {
            "service_name": service_name,
            "instance": selected_instance,
            "base_url": f"http://{selected_instance.host}:{selected_instance.port}"
        }
    }

    create_load_balancer(strategy) {
        if strategy == "round_robin" {
            return RoundRobinLoadBalancer()
        } else if strategy == "least_connections" {
            return LeastConnectionsLoadBalancer()
        } else if strategy == "weighted" {
            return WeightedLoadBalancer()
        } else {
            return RoundRobinLoadBalancer()  // Default
        }
    }

    async start_health_monitoring() {
        while true {
            for service_name in self.services {
                await self.check_service_health(service_name)
            }

            await sleep(10)  // Check every 10 seconds
        }
    }

    async check_service_health(service_name) {
        let health_config = self.health_checks[service_name]

        for instance in self.services[service_name] {
            let health_url = f"http://{instance.host}:{instance.port}{health_config.endpoint}"

            try {
                let response = await http.get(health_url, timeout: health_config.timeout)

                if response.status_code == 200 {
                    instance.status = "healthy"
                    instance.last_health_check = time.now()
                } else {
                    instance.status = "unhealthy"
                    print(f"Health check failed for {service_name} instance {instance.id}: HTTP {response.status_code}")
                }

            } catch (health_error) {
                instance.status = "unhealthy"
                print(f"Health check failed for {service_name} instance {instance.id}: {health_error.message}")
            }
        }
    }
}

// Load balancer implementations
class RoundRobinLoadBalancer {
    constructor() {
        self.current_index = 0
    }

    select_instance(instances) {
        if instances.length == 0 {
            return null
        }

        let selected = instances[self.current_index % instances.length]
        self.current_index += 1

        return selected
    }
}

class LeastConnectionsLoadBalancer {
    constructor() {
        self.connection_counts = {}
    }

    select_instance(instances) {
        if instances.length == 0 {
            return null
        }

        // Find instance with least connections
        let min_connections = float("inf")
        let selected_instance = null

        for instance in instances {
            let connection_count = self.connection_counts.get(instance.id, 0)
            if connection_count < min_connections {
                min_connections = connection_count
                selected_instance = instance
            }
        }

        // Increment connection count
        self.connection_counts[selected_instance.id] = min_connections + 1

        return selected_instance
    }

    release_connection(instance_id) {
        if instance_id in self.connection_counts {
            self.connection_counts[instance_id] = max(0, self.connection_counts[instance_id] - 1)
        }
    }
}
```

### Inter-Service Communication Client

```sona
// Professional service client with circuit breaker pattern
class ServiceClient {
    constructor(service_registry, service_name) {
        self.service_registry = service_registry
        self.service_name = service_name
        self.circuit_breaker = CircuitBreaker(service_name)
        self.retry_config = {
            "max_retries": 3,
            "backoff_factor": 1.5,
            "retry_exceptions": [ConnectionError, TimeoutError]
        }
    }

    async call_service(endpoint, method = "GET", data = null, params = null) {
        return await self.circuit_breaker.call(async func() {
            let service_info = self.service_registry.discover_service(self.service_name)
            let url = service_info.base_url + "/" + endpoint.lstrip("/")

            let attempt = 0
            let last_error = null

            while attempt < self.retry_config.max_retries {
                try {
                    let response = await http.request({
                        "method": method,
                        "url": url,
                        "json": data,
                        "params": params,
                        "timeout": 30,
                        "headers": {
                            "X-Service-Name": self.service_name,
                            "X-Request-ID": generate_request_id()
                        }
                    })

                    if response.status_code >= 200 and response.status_code < 300 {
                        return response.json()
                    } else {
                        throw ServiceError(f"Service call failed: HTTP {response.status_code}")
                    }

                } catch (error) {
                    last_error = error
                    attempt += 1

                    if attempt < self.retry_config.max_retries and error.constructor in self.retry_config.retry_exceptions {
                        let wait_time = self.retry_config.backoff_factor ** attempt
                        await sleep(wait_time)
                        continue
                    } else {
                        break
                    }
                }
            }

            throw last_error
        })
    }

    // Convenience methods
    async get(endpoint, params = null) {
        return await self.call_service(endpoint, "GET", null, params)
    }

    async post(endpoint, data) {
        return await self.call_service(endpoint, "POST", data)
    }

    async put(endpoint, data) {
        return await self.call_service(endpoint, "PUT", data)
    }

    async delete(endpoint) {
        return await self.call_service(endpoint, "DELETE")
    }
}

// Circuit breaker pattern implementation
class CircuitBreaker {
    constructor(service_name, failure_threshold = 5, recovery_timeout = 60) {
        self.service_name = service_name
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout

        self.failure_count = 0
        self.last_failure_time = 0
        self.state = "CLOSED"  // CLOSED, OPEN, HALF_OPEN
    }

    async call(service_function) {
        if self.state == "OPEN" {
            if time.now() - self.last_failure_time > self.recovery_timeout {
                self.state = "HALF_OPEN"
                print(f"Circuit breaker for {self.service_name} entering HALF_OPEN state")
            } else {
                throw CircuitBreakerOpenError(f"Circuit breaker is OPEN for service: {self.service_name}")
            }
        }

        try {
            let result = await service_function()

            # Success - reset failure count and close circuit
            self.failure_count = 0
            if self.state == "HALF_OPEN" {
                self.state = "CLOSED"
                print(f"Circuit breaker for {self.service_name} returned to CLOSED state")
            }

            return result

        } catch (error) {
            self.failure_count += 1
            self.last_failure_time = time.now()

            if self.failure_count >= self.failure_threshold {
                self.state = "OPEN"
                print(f"Circuit breaker for {self.service_name} opened due to {self.failure_count} failures")
            }

            throw error
        }
    }
}
```

---

## Andre's Integration Wisdom

_"Integration is where theory meets reality. In my experience building distributed systems, the magic happens not in the individual components, but in how they communicate, fail gracefully, and recover together. These patterns will serve you well as you build applications that need to work in the real world."_

### Key Takeaways for Professional Integration:

1. **Always Plan for Failure**: Networks fail, services go down, databases become unavailable. Build resilience from day one.

2. **Observability is Essential**: Log everything, monitor all the things, and make debugging distributed systems manageable.

3. **Security by Design**: Authentication, authorization, and secure communication should never be afterthoughts.

4. **Performance Matters**: Use connection pooling, implement caching, and measure everything.

5. **Documentation and Testing**: Integration points are where bugs hide. Test thoroughly and document extensively.

## Hands-On Project: Building a Distributed Task Management System

In our next chapter, we'll put these integration patterns to work by building a complete distributed task management system with multiple services, real-time updates, and professional-grade architecture.

---

**Next Chapter Preview**: Chapter 12 will dive deep into Concurrency and Parallel Programming, where we'll explore async/await patterns, worker pools, and building responsive applications that can handle thousands of concurrent operations.

---

_Remember: Integration is a journey, not a destination. Start simple, measure performance, and gradually add complexity as your application grows. The patterns you've learned here will scale from single-server applications to global distributed systems._

---

## Section 8: Advanced Sona→Python Transpiler Integration

### Bridging Sona and Python Ecosystems

_"The transpiler isn't just a tool—it's a bridge between Sona's elegant syntax and Python's vast ecosystem. This opens up unprecedented integration possibilities."_

### Enterprise Integration Patterns

#### Pattern 1: Hybrid Applications

```sona
// sona_components/business_logic.sona
// Core business logic written in clean Sona syntax
let calculate_customer_score = func(customer) {
    let base_score = customer.purchase_history * 0.3
    let loyalty_bonus = customer.years_active * 0.2
    let engagement_score = customer.interactions * 0.1

    return base_score + loyalty_bonus + engagement_score
}

let process_order = func(order, customer) {
    let score = calculate_customer_score(customer)
    let discount = score > 100 ? 0.1 : 0.0

    return {
        order_id: order.id,
        total: order.amount * (1 - discount),
        customer_score: score,
        discount_applied: discount
    }
}
```

```python
# python_integration/main.py
# Python wrapper that integrates with existing systems
import pandas as pd
import numpy as np
from sqlalchemy import create_engine
from sona_components.business_logic import calculate_customer_score, process_order

class CustomerAnalytics:
    def __init__(self, db_connection):
        self.engine = create_engine(db_connection)

    def bulk_score_customers(self):
        # Load data with pandas
        customers = pd.read_sql("SELECT * FROM customers", self.engine)

        # Apply Sona business logic to each row
        customers['score'] = customers.apply(
            lambda row: calculate_customer_score(row.to_dict()),
            axis=1
        )

        return customers

    def process_order_batch(self, orders_df):
        results = []
        for _, order in orders_df.iterrows():
            customer = self.get_customer(order.customer_id)
            result = process_order(order.to_dict(), customer)
            results.append(result)

        return pd.DataFrame(results)
```

#### Pattern 2: Microservices Integration

```bash
# Deployment structure
microservices/
├── sona-services/
│   ├── pricing-engine.sona      # Pure Sona business logic
│   ├── validation-rules.sona    # Business rules
│   └── calculations.sona        # Mathematical operations
├── python-services/
│   ├── api-gateway.py          # FastAPI/Flask endpoints
│   ├── data-layer.py           # Database interactions
│   └── integration.py          # Service orchestration
└── docker/
    ├── Dockerfile.sona         # Sona service container
    └── Dockerfile.python       # Python service container
```

```dockerfile
# docker/Dockerfile.sona
FROM python:3.9-slim

# Install Sona
COPY requirements.txt .
RUN pip install sona-lang

# Copy and transpile Sona services
COPY sona-services/ /app/sona/
WORKDIR /app

# Transpile all Sona files to Python
RUN sona compile-py sona/pricing-engine.sona --output pricing_engine.py
RUN sona compile-py sona/validation-rules.sona --output validation_rules.py
RUN sona compile-py sona/calculations.sona --output calculations.py

# Run as Python service
CMD ["python", "-c", "from pricing_engine import *; start_service()"]
```

#### Pattern 3: Data Pipeline Integration

```sona
// data_processors/etl_logic.sona
// Business logic for data transformation
let clean_customer_data = func(raw_data) {
    // Sona's clean syntax for complex business rules
    let cleaned = {}

    cleaned.email = raw_data.email.lower().trim()
    cleaned.phone = standardize_phone(raw_data.phone)
    cleaned.name = title_case(raw_data.name)

    // Complex validation logic
    if not is_valid_email(cleaned.email) {
        cleaned.status = "invalid_email"
        return cleaned
    }

    if cleaned.phone.length < 10 {
        cleaned.status = "invalid_phone"
        return cleaned
    }

    cleaned.status = "valid"
    return cleaned
}

let aggregate_sales_data = func(sales_records) {
    let summary = {}

    for record in sales_records {
        let month = record.date.format("YYYY-MM")
        if not summary.has_key(month) {
            summary[month] = {total: 0, count: 0}
        }

        summary[month].total += record.amount
        summary[month].count += 1
    }

    return summary
}
```

```python
# python_pipeline/data_pipeline.py
import apache_beam as beam
from apache_beam.options.pipeline_options import PipelineOptions
from data_processors.etl_logic import clean_customer_data, aggregate_sales_data

class CleanCustomerDataFn(beam.DoFn):
    def process(self, element):
        # Use Sona business logic in Apache Beam pipeline
        cleaned = clean_customer_data(element)
        yield cleaned

class AggregateSalesFn(beam.DoFn):
    def process(self, elements):
        # Use Sona aggregation logic
        summary = aggregate_sales_data(list(elements))
        for period, data in summary.items():
            yield {
                'period': period,
                'total_sales': data['total'],
                'transaction_count': data['count']
            }

def run_pipeline():
    pipeline_options = PipelineOptions()

    with beam.Pipeline(options=pipeline_options) as pipeline:
        (pipeline
         | 'Read Customer Data' >> beam.io.ReadFromBigQuery(
             query='SELECT * FROM customers.raw_data')
         | 'Clean Data' >> beam.ParDo(CleanCustomerDataFn())
         | 'Write Clean Data' >> beam.io.WriteToBigQuery(
             'customers.clean_data'))

if __name__ == '__main__':
    run_pipeline()
```

### Performance Optimization Patterns

#### Pattern 4: Selective Transpilation

```bash
# Build script that optimizes based on usage patterns
#!/bin/bash

echo "Building Sona application with selective transpilation..."

# Transpile performance-critical components
echo "Transpiling hot paths..."
sona compile-py src/calculations/performance_critical.sona --output build/calculations.py --validate

# Keep development components as interpreter-based
echo "Keeping development components interpreted..."
cp src/development/*.sona build/

# Create hybrid runner
cat > build/main.py << EOF
# Hybrid runner - use transpiled code for performance, interpreter for flexibility
from calculations import *  # Transpiled for speed
from sona.interpreter import run_code  # Interpreter for dev features

def run_application():
    # Use transpiled performance-critical code
    results = perform_heavy_calculations()

    # Use interpreter for flexible business rules
    with open('development/business_rules.sona', 'r') as f:
        rules_code = f.read()

    rules_result = run_code(rules_code, {'input_data': results})
    return rules_result

if __name__ == '__main__':
    run_application()
EOF

echo "Build complete!"
```

### Advanced Integration Scenarios

#### Scenario 1: Legacy System Integration

```sona
// legacy_bridge.sona
// Clean interface to legacy systems
let legacy_customer_lookup = func(customer_id) {
    // Sona handles the complex business logic
    let validation_result = validate_customer_id(customer_id)
    if not validation_result.valid {
        return {error: validation_result.message}
    }

    // Transform to legacy format
    let legacy_request = {
        CUST_ID: customer_id.upper(),
        REQ_TYPE: "LOOKUP",
        FORMAT: "XML_V2"
    }

    return legacy_request
}

let parse_legacy_response = func(xml_response) {
    // Business logic for parsing complex legacy responses
    let customer = parse_xml(xml_response)

    // Transform to modern format
    return {
        id: customer.CUST_ID.lower(),
        name: format_name(customer.CUST_NAME),
        email: customer.EMAIL_ADDR,
        status: normalize_status(customer.STAT_CD)
    }
}
```

```python
# legacy_integration.py
import requests
import xml.etree.ElementTree as ET
from legacy_bridge import legacy_customer_lookup, parse_legacy_response

class LegacySystemAdapter:
    def __init__(self, legacy_endpoint):
        self.endpoint = legacy_endpoint

    def get_customer(self, customer_id):
        # Use Sona logic to prepare request
        legacy_request = legacy_customer_lookup(customer_id)

        if 'error' in legacy_request:
            raise ValueError(legacy_request['error'])

        # Make actual legacy system call
        response = requests.post(
            self.endpoint,
            data=legacy_request,
            headers={'Content-Type': 'application/xml'}
        )

        # Use Sona logic to parse response
        customer_data = parse_legacy_response(response.text)
        return customer_data
```

#### Scenario 2: Real-time Analytics Integration

```sona
// analytics_processors.sona
// Real-time event processing logic
let process_user_event = func(event) {
    let processed = {
        timestamp: event.timestamp,
        user_id: event.user_id,
        event_type: event.type
    }

    // Complex business rules for different event types
    if event.type == "purchase" {
        processed.value = calculate_purchase_value(event.data)
        processed.category = categorize_purchase(event.data)
        processed.points_earned = calculate_points(processed.value)
    } else if event.type == "page_view" {
        processed.page_category = categorize_page(event.data.url)
        processed.engagement_score = calculate_engagement(event.data)
    }

    // Determine if this event triggers alerts
    processed.alerts = check_alert_conditions(processed)

    return processed
}

let aggregate_user_session = func(events) {
    let session_data = {
        start_time: events[0].timestamp,
        end_time: events[-1].timestamp,
        event_count: events.length,
        total_value: 0,
        categories: []
    }

    for event in events {
        if event.has_key("value") {
            session_data.total_value += event.value
        }
        if event.has_key("category") and not session_data.categories.contains(event.category) {
            session_data.categories.append(event.category)
        }
    }

    session_data.duration = session_data.end_time - session_data.start_time
    session_data.avg_value_per_event = session_data.total_value / session_data.event_count

    return session_data
}
```

```python
# real_time_analytics.py
import asyncio
import aioredis
from kafka import KafkaConsumer
from analytics_processors import process_user_event, aggregate_user_session

class RealTimeAnalytics:
    def __init__(self):
        self.redis = aioredis.from_url("redis://localhost")
        self.consumer = KafkaConsumer('user_events')

    async def process_event_stream(self):
        for message in self.consumer:
            event_data = json.loads(message.value)

            # Use Sona business logic for event processing
            processed_event = process_user_event(event_data)

            # Store in Redis for real-time queries
            await self.redis.hset(
                f"user:{processed_event['user_id']}:latest",
                mapping=processed_event
            )

            # Add to user session buffer
            session_key = f"session:{processed_event['user_id']}"
            await self.redis.lpush(session_key, json.dumps(processed_event))
            await self.redis.expire(session_key, 3600)  # 1 hour session window

            # Check if we should aggregate session data
            session_length = await self.redis.llen(session_key)
            if session_length >= 10:  # Aggregate every 10 events
                session_events = await self.redis.lrange(session_key, 0, -1)
                events = [json.loads(e) for e in session_events]

                # Use Sona logic for session aggregation
                session_summary = aggregate_user_session(events)

                # Store aggregated data
                await self.redis.hset(
                    f"user:{processed_event['user_id']}:session_summary",
                    mapping=session_summary
                )

if __name__ == '__main__':
    analytics = RealTimeAnalytics()
    asyncio.run(analytics.process_event_stream())
```

### Production Deployment Patterns

#### Pattern 5: Container Orchestration

```yaml
# docker-compose.yml
version: "3.8"
services:
  sona-business-logic:
    build:
      context: .
      dockerfile: Dockerfile.sona
    volumes:
      - ./sona-src:/app/sona-src
    command: |
      sh -c "
        sona compile-py sona-src/pricing.sona --output pricing.py &&
        sona compile-py sona-src/validation.sona --output validation.py &&
        python -m pricing_service
      "
    environment:
      - TRANSPILE_ON_START=true
      - VALIDATE_OUTPUT=true

  python-api-gateway:
    build:
      context: .
      dockerfile: Dockerfile.python
    ports:
      - "8000:8000"
    depends_on:
      - sona-business-logic
    volumes:
      - transpiled-code:/app/transpiled
    environment:
      - SONA_MODULES_PATH=/app/transpiled

volumes:
  transpiled-code:
```

#### Pattern 6: CI/CD Integration

```yaml
# .github/workflows/sona-transpiler.yml
name: Sona Transpiler Build and Test

on: [push, pull_request]

jobs:
  transpile-and-test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v2

      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: "3.9"

      - name: Install Sona
        run: |
          pip install sona-lang

      - name: Transpile Sona Code
        run: |
          mkdir -p build/transpiled
          find src -name "*.sona" -exec sona compile-py {} --output build/transpiled/{/.}.py --validate \;

      - name: Test Transpiled Code
        run: |
          python -m pytest tests/test_transpiled/ -v

      - name: Performance Benchmark
        run: |
          python benchmark/compare_interpreter_vs_transpiler.py

      - name: Upload Transpiled Artifacts
        uses: actions/upload-artifact@v2
        with:
          name: transpiled-python-code
          path: build/transpiled/
```

### Best Practices for Production Integration

#### Development Guidelines

1. **Separation of Concerns**: Keep business logic in Sona, integration code in Python
2. **Testing Strategy**: Test both Sona source and transpiled Python
3. **Version Control**: Track both source and generated code appropriately
4. **Documentation**: Document the integration patterns and deployment processes

#### Performance Considerations

1. **Selective Transpilation**: Only transpile performance-critical paths
2. **Caching**: Cache transpiled code in production environments
3. **Monitoring**: Monitor both Sona interpreter and Python transpiler performance
4. **Profiling**: Use Python profiling tools on transpiled code

#### Security Best Practices

1. **Code Review**: Review both Sona source and generated Python
2. **Dependency Management**: Secure both Sona and Python dependencies
3. **Validation**: Always validate transpiled code before deployment
4. **Isolation**: Run transpiled code in appropriate security contexts
