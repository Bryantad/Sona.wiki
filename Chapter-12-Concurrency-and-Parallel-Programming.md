# Chapter 12: Concurrency and Parallel Programming 🚀

## 🎯 Chapter Overview
**Age Range**: 12-55+ years old  
**Difficulty**: Intermediate to Advanced  
**Prerequisites**: Chapters 1-11 completed  
**Time to Complete**: 3-4 hours

### 🧠 Accessibility Features
- **ADHD-Friendly**: Clear progress indicators and focused sections
- **Autism Support**: Structured explanations with consistent patterns
- **Learning Disabilities**: Multiple explanation formats and visual aids
- **Executive Function**: Step-by-step guidance with clear checkpoints
- **Sensory Processing**: Organized layout with clear visual hierarchy
- **Motor Impairments**: Copy-paste friendly code examples

---

## 🌟 What You'll Learn Today

Think of concurrency like a busy kitchen during dinner rush:
- **Sequential cooking**: One chef makes one dish at a time (slow!)
- **Concurrent cooking**: Multiple chefs work on different dishes simultaneously (fast!)

### 🎉 By the end of this chapter, you'll be able to:
- ✅ Write programs that do many things at once
- ✅ Build super-fast applications that don't freeze up
- ✅ Handle thousands of users at the same time
- ✅ Make your computer use all its power (not just 1 core!)
- ✅ Create real-time applications like chat systems

---

## 🧭 Learning Path Options

### 🎮 **For Young Learners (Ages 12-16)**
Focus on: Basic async patterns, simple examples, gaming applications

### 🎓 **For Students (Ages 17-25)**
Focus on: Web development, API handling, practical projects

### 💼 **For Professionals (Ages 26-55+)**
Focus on: Enterprise patterns, performance optimization, scalability

### 🌈 **For Neurodivergent Learners**
Focus on: Structured explanations, clear examples, consistent patterns

---

## 🧩 Understanding Concurrency: The Simple Way

### 🎭 Real-World Analogy
Imagine you're at a restaurant:

**Sequential Service (Old Way):**
```
👨‍🍳 Chef serves Customer 1 → Customer 2 → Customer 3
⏱️ Time: 30 minutes total
😞 Result: Long wait times, unhappy customers
```

**Concurrent Service (Sona Way):**
```
👨‍🍳 Chef 1 serves Customer 1 } Same time!
👩‍🍳 Chef 2 serves Customer 2 } Same time!
👨‍🍳 Chef 3 serves Customer 3 } Same time!
⏱️ Time: 10 minutes total
😊 Result: Happy customers, efficient service
```

### 🎯 Chapter Goals
- **Primary**: Master concurrent programming in Sona
- **Secondary**: Build responsive, high-performance applications
- **Bonus**: Understand how modern computers really work

---

## 🚀 Section 1: Foundations of Async Programming

### 🎯 Section Goal
Learn the basics of asynchronous programming - making your programs do multiple things at once without freezing up!

### 🧠 Why Async Programming Matters

**The Problem**: Traditional programs wait for things to finish
```
User clicks "Download File" → Program freezes → User gets frustrated 😤
```

**The Solution**: Async programming lets programs stay responsive
```
User clicks "Download File" → Program continues working → User stays happy 😊
```

### 🔧 Understanding Sona's Async Model

```sona
think "Async programming is like having superpowers for your programs"

function basic_async_example():
    show "🎯 Learning async programming step by step"
    
    think "Example 1: Basic async function"
    async function fetch_user_data(user_id):
        show "📡 Fetching user data for ID: " + str(user_id)
        
        think "Simulate network delay (like calling a website)"
        await sleep(1)  # Wait 1 second
        
        think "Return some fake user data"
        return {
            "id": user_id,
            "name": "User " + str(user_id),
            "email": "user" + str(user_id) + "@example.com",
            "status": "active"
        }
    
    think "Example 2: Multiple async operations working together"
    async function get_user_dashboard(user_id):
        show "📊 Building user dashboard..."
        
        think "Start all these operations at the same time!"
        user_profile = fetch_user_profile(user_id)
        user_posts = fetch_user_posts(user_id)
        user_followers = fetch_user_followers(user_id)
        
        think "Wait for all operations to complete"
        results = await all([user_profile, user_posts, user_followers])
        
        show "✅ Dashboard ready! Got profile, posts, and followers"
        return {
            "profile": results[0],
            "posts": results[1],
            "followers": results[2]
        }
    
    think "Example 3: Helper functions for the dashboard"
    async function fetch_user_profile(user_id):
        await sleep(0.5)  # Simulate API call
        return {
            "user_id": user_id,
            "bio": "I love coding!",
            "location": "Everywhere",
            "join_date": "2024-01-01"
        }
    
    async function fetch_user_posts(user_id):
        await sleep(0.7)  # Simulate API call
        return [
            {"id": 1, "title": "My First Post", "likes": 10},
            {"id": 2, "title": "Learning Sona", "likes": 25},
            {"id": 3, "title": "Async is Amazing", "likes": 15}
        ]
    
    async function fetch_user_followers(user_id):
        await sleep(0.3)  # Simulate API call
        return [
            {"id": 101, "name": "Alice", "following_since": "2024-02-01"},
            {"id": 102, "name": "Bob", "following_since": "2024-02-15"},
            {"id": 103, "name": "Charlie", "following_since": "2024-03-01"}
        ]

think "Let's test our async functions!"
show "🧪 Testing async operations..."

async function test_async_basics():
    show "=== Testing Basic Async Operations ==="
    
    think "Test 1: Single async operation"
    user_data = await fetch_user_data(123)
    show "👤 User data: " + user_data["name"] + " (" + user_data["email"] + ")"
    
    think "Test 2: Multiple operations working together"
    dashboard = await get_user_dashboard(123)
    show "📊 Dashboard loaded!"
    show "  Profile: " + dashboard["profile"]["bio"]
    show "  Posts: " + str(len(dashboard["posts"])) + " posts found"
    show "  Followers: " + str(len(dashboard["followers"])) + " followers"
    
    show "✅ All async tests completed!"

think "Run the async tests"
run_async(test_async_basics())
```

### 🎓 Advanced Async: Processing Many Users

```sona
think "Let's build a system that can handle lots of users at once"

async function process_user_batch(user_ids):
    show "⚡ Processing " + str(len(user_ids)) + " users in batches..."
    
    results = []
    errors = []
    
    think "Process users in small groups to avoid overwhelming the system"
    batch_size = 10
    
    for batch_start in range(0, len(user_ids), batch_size):
        batch_end = min(batch_start + batch_size, len(user_ids))
        batch_ids = user_ids[batch_start:batch_end]
        
        show "📦 Processing batch " + str(batch_start // batch_size + 1) + " (" + str(len(batch_ids)) + " users)"
        
        think "Process this batch of users at the same time"
        batch_tasks = []
        for user_id in batch_ids:
            task = fetch_user_data(user_id)
            batch_tasks.append(task)
        
        think "Wait for all tasks in this batch to complete"
        try:
            batch_results = await all(batch_tasks)
            results.extend(batch_results)
            show "✅ Batch completed successfully"
        except Exception as e:
            show "❌ Batch failed: " + str(e)
            errors.append({"batch": batch_start, "error": str(e)})
        
        think "Brief pause between batches to be nice to the server"
        when batch_end < len(user_ids):
            await sleep(0.1)  # 100ms pause
    
    show "🎉 Batch processing complete!"
    show "  Processed: " + str(len(results)) + " users"
    show "  Errors: " + str(len(errors)) + " batches failed"
    
    return {
        "results": results,
        "errors": errors,
        "processed_count": len(results),
        "error_count": len(errors)
    }

think "Let's test batch processing"
show "🧪 Testing batch processing..."

async function test_batch_processing():
    think "Create a list of user IDs to process"
    user_ids = list(range(1, 51))  # Users 1 to 50
    
    show "🚀 Starting batch processing for " + str(len(user_ids)) + " users"
    
    start_time = time.now()
    results = await process_user_batch(user_ids)
    end_time = time.now()
    
    processing_time = end_time - start_time
    
    show "📊 Batch Processing Results:"
    show "  Total users: " + str(len(user_ids))
    show "  Successfully processed: " + str(results["processed_count"])
    show "  Errors: " + str(results["error_count"])
    show "  Processing time: " + str(round(processing_time, 2)) + " seconds"
    show "  Average time per user: " + str(round(processing_time / len(user_ids), 3)) + " seconds"
    
    when results["processed_count"] > 0:
        show "  First user processed: " + results["results"][0]["name"]

think "Run the batch processing test"
run_async(test_batch_processing())
```

### 💡 Learning Checkpoint 1
**🎯 What did we just learn?**
- How to write async functions that don't freeze your program
- How to run multiple operations at the same time
- How to process lots of data efficiently in batches
- How to handle errors gracefully in async code

**🧠 Key Concepts:**
- `async function` - A function that can pause and resume
- `await` - Wait for an async operation to complete
- `all()` - Run multiple async operations together
- `sleep()` - Pause execution for a specific time

**🎮 For Young Learners:** Think of async like playing a video game where you can do multiple quests at once!

**🎓 For Students:** This is like studying for multiple exams simultaneously instead of one at a time.

**💼 For Professionals:** This is essential for building responsive web applications and APIs.

---

## 🏗️ Section 2: Advanced Async Task Management

### 🎯 Section Goal
Build a professional task management system that can handle thousands of operations concurrently while keeping everything organized and monitored.

### 🧠 The Challenge: Managing Chaos

Imagine you're running a pizza delivery service:
- **Without Task Management**: Orders pile up, drivers get confused, customers wait forever
- **With Task Management**: Orders are organized, drivers get clear instructions, customers are happy

### 🔧 Building a Professional Async Task Manager

```sona
think "Let's build a system that can handle thousands of tasks like a pro"

class AsyncTaskManager:
    function __init__(max_concurrent):
        self.running_tasks = {}
        self.completed_tasks = {}
        self.failed_tasks = {}
        self.task_queue = []
        self.max_concurrent = max_concurrent or 100
        self.current_running = 0
        self.task_counter = 0
        self.is_processing = False
        self.stats = {
            "total_submitted": 0,
            "total_completed": 0,
            "total_failed": 0,
            "average_processing_time": 0.0
        }
        
        show "🏗️ Task Manager initialized - Max concurrent: " + str(self.max_concurrent)
    
    function submit_task(task_function, args, metadata):
        think "Submit a new task for processing"
        
        self.task_counter += 1
        task_id = "task_" + str(self.task_counter)
        
        task = {
            "id": task_id,
            "function": task_function,
            "args": args or [],
            "metadata": metadata or {},
            "created_at": time.now(),
            "status": "queued",
            "result": None,
            "error": None,
            "start_time": None,
            "end_time": None
        }
        
        self.task_queue.append(task)
        self.stats["total_submitted"] += 1
        
        show "📝 Task submitted: " + task_id + " (Queue size: " + str(len(self.task_queue)) + ")"
        
        think "Start processing if not already running"
        when not self.is_processing:
            self.start_processing()
        
        return task_id
    
    async function start_processing():
        think "Start the main task processing loop"
        
        when self.is_processing:
            return  # Already processing
        
        self.is_processing = True
        show "🚀 Task processing started"
        
        while len(self.task_queue) > 0 or self.current_running > 0:
            think "Process tasks while staying under the limit"
            
            while len(self.task_queue) > 0 and self.current_running < self.max_concurrent:
                task = self.task_queue.pop(0)
                await self.execute_task(task)
            
            think "Brief pause to avoid overwhelming the system"
            await sleep(0.01)  # 10ms pause
        
        self.is_processing = False
        show "🏁 Task processing completed"
    
    async function execute_task(task):
        think "Execute a single task"
        
        task_id = task["id"]
        task["status"] = "running"
        task["start_time"] = time.now()
        
        self.running_tasks[task_id] = task
        self.current_running += 1
        
        show "⚡ Starting task: " + task_id
        
        try:
            think "Call the actual task function"
            result = await task["function"](*task["args"])
            
            think "Task completed successfully"
            task["result"] = result
            task["status"] = "completed"
            task["end_time"] = time.now()
            
            self.completed_tasks[task_id] = task
            self.stats["total_completed"] += 1
            
            show "✅ Task completed: " + task_id
            
        except Exception as e:
            think "Task failed with error"
            task["error"] = str(e)
            task["status"] = "failed"
            task["end_time"] = time.now()
            
            self.failed_tasks[task_id] = task
            self.stats["total_failed"] += 1
            
            show "❌ Task failed: " + task_id + " - " + str(e)
        
        finally:
            think "Clean up after task completion"
            when task_id in self.running_tasks:
                del self.running_tasks[task_id]
            self.current_running -= 1
            
            think "Update average processing time"
            self.update_processing_stats(task)
    
    function update_processing_stats(task):
        think "Update performance statistics"
        
        when task["start_time"] and task["end_time"]:
            processing_time = task["end_time"] - task["start_time"]
            
            think "Calculate running average"
            total_completed = self.stats["total_completed"]
            current_average = self.stats["average_processing_time"]
            
            new_average = ((current_average * (total_completed - 1)) + processing_time) / total_completed
            self.stats["average_processing_time"] = new_average
    
    function get_task_status(task_id):
        think "Get the current status of a task"
        
        when task_id in self.running_tasks:
            return {
                "status": "running",
                "task": self.running_tasks[task_id]
            }
        
        when task_id in self.completed_tasks:
            return {
                "status": "completed",
                "task": self.completed_tasks[task_id]
            }
        
        when task_id in self.failed_tasks:
            return {
                "status": "failed",
                "task": self.failed_tasks[task_id]
            }
        
        return {
            "status": "not_found",
            "task": None
        }
    
    async function wait_for_task(task_id, timeout):
        think "Wait for a specific task to complete"
        
        start_time = time.now()
        
        while True:
            status = self.get_task_status(task_id)
            
            when status["status"] in ["completed", "failed"]:
                return status
            
            when timeout and (time.now() - start_time) > timeout:
                raise TimeoutError("Task " + task_id + " did not complete within " + str(timeout) + " seconds")
            
            await sleep(0.1)  # Check every 100ms
    
    function get_stats():
        think "Get comprehensive system statistics"
        
        return {
            "submitted": self.stats["total_submitted"],
            "completed": self.stats["total_completed"],
            "failed": self.stats["total_failed"],
            "running": self.current_running,
            "queued": len(self.task_queue),
            "success_rate": self.stats["total_completed"] / max(1, self.stats["total_submitted"]) * 100,
            "average_time": round(self.stats["average_processing_time"], 3)
        }
    
    function get_system_health():
        think "Get overall system health status"
        
        stats = self.get_stats()
        
        when stats["success_rate"] >= 95:
            health = "excellent"
        elif stats["success_rate"] >= 80:
            health = "good"
        elif stats["success_rate"] >= 60:
            health = "fair"
        else:
            health = "poor"
        
        return {
            "health": health,
            "stats": stats,
            "recommendations": self.get_recommendations(stats)
        }
    
    function get_recommendations(stats):
        think "Provide performance recommendations"
        
        recommendations = []
        
        when stats["success_rate"] < 80:
            recommendations.append("Consider reviewing failed tasks for common issues")
        
        when stats["average_time"] > 5.0:
            recommendations.append("Tasks are taking longer than expected - consider optimization")
        
        when stats["queued"] > 100:
            recommendations.append("Queue is getting large - consider increasing max_concurrent")
        
        when len(recommendations) == 0:
            recommendations.append("System is running optimally!")
        
        return recommendations

think "Let's test our task manager with various scenarios"
show "🧪 Testing Async Task Manager..."

async function test_task_manager():
    show "=== Testing Professional Task Manager ==="
    
    think "Create a task manager that can handle 20 concurrent tasks"
    task_manager = AsyncTaskManager(max_concurrent=20)
    
    think "Test 1: Simple task submission"
    async function simple_task(task_name, duration):
        show "🔄 Processing: " + task_name
        await sleep(duration)
        return "Task " + task_name + " completed in " + str(duration) + "s"
    
    think "Submit several tasks"
    task_ids = []
    for i in range(1, 11):
        task_id = task_manager.submit_task(
            simple_task,
            ["Task_" + str(i), random.uniform(0.5, 2.0)],
            {"priority": "normal", "category": "test"}
        )
        task_ids.append(task_id)
    
    think "Wait a bit for processing to start"
    await sleep(1)
    
    think "Check system health"
    health = task_manager.get_system_health()
    show "🏥 System Health: " + health["health"]
    show "📊 Stats: " + str(health["stats"]["running"]) + " running, " + str(health["stats"]["queued"]) + " queued"
    
    think "Test 2: Wait for specific task completion"
    first_task_id = task_ids[0]
    show "⏳ Waiting for task: " + first_task_id
    
    try:
        result = await task_manager.wait_for_task(first_task_id, timeout=10)
        show "✅ Task result: " + result["task"]["result"]
    except TimeoutError as e:
        show "⏰ Task timed out: " + str(e)
    
    think "Test 3: Submit a task that will fail"
    async function failing_task():
        await sleep(0.5)
        raise Exception("This task was designed to fail")
    
    failing_task_id = task_manager.submit_task(failing_task, [], {"test": "failure"})
    
    think "Wait for all tasks to complete"
    await sleep(5)
    
    think "Test 4: Check final statistics"
    final_stats = task_manager.get_stats()
    show "📊 Final Statistics:"
    show "  Total submitted: " + str(final_stats["submitted"])
    show "  Completed: " + str(final_stats["completed"])
    show "  Failed: " + str(final_stats["failed"])
    show "  Success rate: " + str(round(final_stats["success_rate"], 1)) + "%"
    show "  Average processing time: " + str(final_stats["average_time"]) + "s"
    
    think "Test 5: Check system health and recommendations"
    final_health = task_manager.get_system_health()
    show "🏥 Final System Health: " + final_health["health"]
    show "💡 Recommendations:"
    for recommendation in final_health["recommendations"]:
        show "  - " + recommendation

think "Run the comprehensive task manager test"
run_async(test_task_manager())
```

### 💡 Learning Checkpoint 2
**🎯 What did we just learn?**
- How to build a professional task management system
- How to handle thousands of concurrent operations safely
- How to monitor system health and performance
- How to provide intelligent recommendations for optimization

**🧠 Key Concepts:**
- **Task Queue**: Organized waiting line for tasks
- **Concurrent Limits**: Preventing system overload
- **Performance Monitoring**: Tracking success rates and timing
- **System Health**: Overall status and recommendations

**🎮 For Young Learners:** Think of this like managing a busy restaurant kitchen with multiple chefs!

**🎓 For Students:** This is like managing group projects with deadlines and progress tracking.

**💼 For Professionals:** This is essential for building scalable production systems.

---

## Section 3: Worker Pools and CPU-Intensive Tasks

### Building a Professional Worker Pool

```sona
// Advanced worker pool for CPU-intensive operations
class WorkerPool {
    workers: []
    work_queue: Queue
    result_queue: Queue
    worker_count: int
    is_running: bool

    constructor(worker_count = null) {
        self.worker_count = worker_count or system.cpu_count()
        self.workers = []
        self.work_queue = Queue()
        self.result_queue = Queue()
        self.is_running = false
        self.completed_jobs = {}
        self.job_counter = 0
    }

    // Start the worker pool
    async start() {
        if self.is_running {
            return
        }

        self.is_running = true

        // Spawn worker processes
        for i in range(self.worker_count) {
            let worker = WorkerProcess(
                worker_id: i,
                work_queue: self.work_queue,
                result_queue: self.result_queue
            )

            await worker.start()
            self.workers.append(worker)
        }

        // Start result collector
        self.start_result_collector()

        print(f"Worker pool started with {self.worker_count} workers")
    }

    // Stop the worker pool
    async stop() {
        if not self.is_running {
            return
        }

        self.is_running = false

        // Send stop signals to all workers
        for worker in self.workers {
            await self.work_queue.put({"type": "STOP"})
        }

        // Wait for workers to finish
        for worker in self.workers {
            await worker.wait_for_completion()
        }

        print("Worker pool stopped")
    }

    // Submit work to the pool
    async submit_work(work_function, data, metadata = {}) {
        if not self.is_running {
            throw PoolNotRunningError("Worker pool is not running")
        }

        self.job_counter += 1
        let job_id = f"job_{self.job_counter}"

        let work_item = {
            "type": "WORK",
            "job_id": job_id,
            "function": work_function,
            "data": data,
            "metadata": metadata,
            "submitted_at": time.now()
        }

        await self.work_queue.put(work_item)

        return job_id
    }

    // Get job result
    async get_result(job_id, timeout = null) {
        let start_time = time.now()

        while true {
            if job_id in self.completed_jobs {
                return self.completed_jobs[job_id]
            }

            if timeout and (time.now() - start_time) > timeout {
                throw TimeoutError(f"Job {job_id} did not complete within {timeout} seconds")
            }

            await sleep(0.01)
        }
    }

    // Result collection from workers
    async start_result_collector() {
        while self.is_running {
            try {
                let result = await self.result_queue.get(timeout: 1)
                if result {
                    self.completed_jobs[result.job_id] = result
                }
            } catch (TimeoutError) {
                continue  // Normal timeout, continue collecting
            } catch (collector_error) {
                log_error("result_collector_error", {
                    "error": collector_error.message
                })
            }
        }
    }

    // Map operation across multiple data items
    async map(work_function, data_items, chunk_size = null) {
        if not chunk_size {
            chunk_size = max(1, data_items.length / (self.worker_count * 2))
        }

        let job_ids = []

        // Split data into chunks
        for i in range(0, data_items.length, chunk_size) {
            let chunk = data_items[i:i + chunk_size]
            let job_id = await self.submit_work(work_function, chunk)
            job_ids.append(job_id)
        }

        // Collect all results
        let results = []
        for job_id in job_ids {
            let result = await self.get_result(job_id)
            if result.success {
                results.extend(result.data)
            } else {
                throw WorkerError(f"Job {job_id} failed: {result.error}")
            }
        }

        return results
    }
}

// Individual worker process
class WorkerProcess {
    constructor(worker_id, work_queue, result_queue) {
        self.worker_id = worker_id
        self.work_queue = work_queue
        self.result_queue = result_queue
        self.process = null
        self.is_running = false
    }

    async start() {
        self.process = Process(target: self.worker_main)
        await self.process.start()
        self.is_running = true
        print(f"Worker {self.worker_id} started")
    }

    async worker_main() {
        while true {
            try {
                let work_item = await self.work_queue.get()

                if work_item.type == "STOP" {
                    break
                }

                if work_item.type == "WORK" {
                    await self.process_work(work_item)
                }

            } catch (worker_error) {
                log_error("worker_error", {
                    "worker_id": self.worker_id,
                    "error": worker_error.message
                })
            }
        }

        print(f"Worker {self.worker_id} shutting down")
    }

    async process_work(work_item) {
        let start_time = time.now()

        try {
            // Execute the work function
            let result_data = work_item.function(work_item.data)

            let result = {
                "job_id": work_item.job_id,
                "worker_id": self.worker_id,
                "success": true,
                "data": result_data,
                "execution_time": time.now() - start_time,
                "completed_at": time.now()
            }

            await self.result_queue.put(result)

        } catch (work_error) {
            let result = {
                "job_id": work_item.job_id,
                "worker_id": self.worker_id,
                "success": false,
                "error": work_error.message,
                "execution_time": time.now() - start_time,
                "failed_at": time.now()
            }

            await self.result_queue.put(result)
        }
    }

    async wait_for_completion() {
        if self.process {
            await self.process.wait()
        }
    }
}
```

### Example: Parallel Image Processing

```sona
// Real-world example: Parallel image processing system
class ImageProcessor {
    worker_pool: WorkerPool

    constructor(worker_count = null) {
        self.worker_pool = WorkerPool(worker_count)
    }

    async start() {
        await self.worker_pool.start()
    }

    async stop() {
        await self.worker_pool.stop()
    }

    // Process multiple images in parallel
    async process_images(image_paths, operations) {
        let processing_tasks = image_paths.map(image_path => {
            return {
                "image_path": image_path,
                "operations": operations
            }
        })

        print(f"Processing {image_paths.length} images with {operations.length} operations each...")

        let results = await self.worker_pool.map(
            self.process_single_image,
            processing_tasks,
            chunk_size: 5  // Process 5 images per worker batch
        )

        return results
    }

    // Worker function for processing a single image
    func process_single_image(task_data) {
        let image_path = task_data.image_path
        let operations = task_data.operations

        try {
            // Load image
            let image = Image.load(image_path)
            let original_size = image.size

            print(f"Processing image: {image_path}")

            // Apply operations sequentially
            for operation in operations {
                if operation.type == "resize" {
                    image = image.resize(operation.width, operation.height)
                } elif operation.type == "rotate" {
                    image = image.rotate(operation.angle)
                } elif operation.type == "filter" {
                    image = image.apply_filter(operation.filter_name)
                } elif operation.type == "crop" {
                    image = image.crop(operation.x, operation.y, operation.width, operation.height)
                } elif operation.type == "adjust_brightness" {
                    image = image.adjust_brightness(operation.factor)
                } elif operation.type == "adjust_contrast" {
                    image = image.adjust_contrast(operation.factor)
                }
            }

            // Generate output path
            let file_ext = path.get_extension(image_path)
            let file_name = path.get_filename_without_extension(image_path)
            let output_path = f"processed_{file_name}_" + time.timestamp() + file_ext

            // Save processed image
            image.save(output_path)

            return {
                "input_path": image_path,
                "output_path": output_path,
                "original_size": original_size,
                "final_size": image.size,
                "operations_applied": operations.length,
                "success": true
            }

        } catch (processing_error) {
            return {
                "input_path": image_path,
                "error": processing_error.message,
                "success": false
            }
        }
    }

    // Batch resize with different sizes
    async batch_resize(image_paths, target_sizes) {
        let resize_tasks = []

        for image_path in image_paths {
            for size in target_sizes {
                resize_tasks.append({
                    "image_path": image_path,
                    "operations": [{
                        "type": "resize",
                        "width": size.width,
                        "height": size.height
                    }]
                })
            }
        }

        return await self.worker_pool.map(
            self.process_single_image,
            resize_tasks,
            chunk_size: 10
        )
    }
}

// Usage example
async func main() {
    let processor = ImageProcessor(worker_count: 8)
    await processor.start()

    try {
        let image_paths = [
            "photo1.jpg", "photo2.jpg", "photo3.jpg",
            "photo4.jpg", "photo5.jpg"
        ]

        let operations = [
            {"type": "resize", "width": 800, "height": 600},
            {"type": "adjust_brightness", "factor": 1.1},
            {"type": "adjust_contrast", "factor": 1.05}
        ]

        let results = await processor.process_images(image_paths, operations)

        let successful = results.filter(r => r.success)
        let failed = results.filter(r => not r.success)

        print(f"Processing complete: {successful.length} successful, {failed.length} failed")

        for result in successful {
            print(f"✓ {result.input_path} → {result.output_path}")
        }

        for result in failed {
            print(f"✗ {result.input_path}: {result.error}")
        }

    } finally {
        await processor.stop()
    }
}
```

---

## Section 3: Thread Safety and Synchronization

### Building Thread-Safe Data Structures

```sona
// Thread-safe queue with advanced features
class ThreadSafeQueue {
    _items: []
    _lock: Lock
    _not_empty: Condition
    _not_full: Condition
    _max_size: int

    constructor(max_size = null) {
        self._items = []
        self._lock = Lock()
        self._not_empty = Condition(self._lock)
        self._not_full = Condition(self._lock)
        self._max_size = max_size
    }

    async put(item, timeout = null) {
        async with self._lock {
            // Wait for space if queue is full
            if self._max_size {
                let deadline = timeout ? time.now() + timeout : null

                while self._items.length >= self._max_size {
                    if deadline and time.now() >= deadline {
                        throw QueueFullError("Queue is full and timeout exceeded")
                    }

                    await self._not_full.wait(timeout: deadline ? deadline - time.now() : null)
                }
            }

            self._items.append(item)
            self._not_empty.notify()
        }
    }

    async get(timeout = null) {
        async with self._lock {
            let deadline = timeout ? time.now() + timeout : null

            while self._items.length == 0 {
                if deadline and time.now() >= deadline {
                    throw QueueEmptyError("Queue is empty and timeout exceeded")
                }

                await self._not_empty.wait(timeout: deadline ? deadline - time.now() : null)
            }

            let item = self._items.pop(0)
            self._not_full.notify()
            return item
        }
    }

    async peek() {
        async with self._lock {
            if self._items.length == 0 {
                return null
            }
            return self._items[0]
        }
    }

    size() {
        async with self._lock {
            return self._items.length
        }
    }

    is_empty() {
        async with self._lock {
            return self._items.length == 0
        }
    }

    is_full() {
        async with self._lock {
            return self._max_size and self._items.length >= self._max_size
        }
    }
}

// Thread-safe cache with TTL support
class ThreadSafeCache {
    _data: {}
    _timestamps: {}
    _lock: RWLock
    _default_ttl: float

    constructor(default_ttl = 3600) {  // 1 hour default
        self._data = {}
        self._timestamps = {}
        self._lock = RWLock()
        self._default_ttl = default_ttl

        // Start cleanup background task
        self.start_cleanup_task()
    }

    async get(key, default = null) {
        async with self._lock.read() {
            if key not in self._data {
                return default
            }

            // Check if expired
            if self._is_expired(key) {
                return default
            }

            return self._data[key]
        }
    }

    async set(key, value, ttl = null) {
        let expiry_time = time.now() + (ttl or self._default_ttl)

        async with self._lock.write() {
            self._data[key] = value
            self._timestamps[key] = expiry_time
        }
    }

    async delete(key) {
        async with self._lock.write() {
            if key in self._data {
                delete self._data[key]
                delete self._timestamps[key]
                return true
            }
            return false
        }
    }

    async clear() {
        async with self._lock.write() {
            self._data = {}
            self._timestamps = {}
        }
    }

    async keys() {
        async with self._lock.read() {
            let current_time = time.now()
            return self._data.keys().filter(key =>
                self._timestamps[key] > current_time
            )
        }
    }

    _is_expired(key) {
        return self._timestamps[key] <= time.now()
    }

    async start_cleanup_task() {
        while true {
            await sleep(60)  // Cleanup every minute
            await self.cleanup_expired()
        }
    }

    async cleanup_expired() {
        async with self._lock.write() {
            let current_time = time.now()
            let expired_keys = []

            for key in self._timestamps {
                if self._timestamps[key] <= current_time {
                    expired_keys.append(key)
                }
            }

            for key in expired_keys {
                delete self._data[key]
                delete self._timestamps[key]
            }

            if expired_keys.length > 0 {
                print(f"Cleaned up {expired_keys.length} expired cache entries")
            }
        }
    }
}
```

### Producer-Consumer Pattern Implementation

```sona
// Advanced producer-consumer system with backpressure
class ProducerConsumerSystem {
    buffer: ThreadSafeQueue
    producers: []
    consumers: []
    is_running: bool
    stats: {}

    constructor(buffer_size = 1000) {
        self.buffer = ThreadSafeQueue(max_size: buffer_size)
        self.producers = []
        self.consumers = []
        self.is_running = false
        self.stats = {
            "produced": 0,
            "consumed": 0,
            "errors": 0
        }
    }

    // Add producer
    add_producer(producer_function, producer_id = null) {
        if not producer_id {
            producer_id = f"producer_{self.producers.length + 1}"
        }

        let producer = {
            "id": producer_id,
            "function": producer_function,
            "task": null,
            "is_running": false
        }

        self.producers.append(producer)
        print(f"Added producer: {producer_id}")
    }

    // Add consumer
    add_consumer(consumer_function, consumer_id = null) {
        if not consumer_id {
            consumer_id = f"consumer_{self.consumers.length + 1}"
        }

        let consumer = {
            "id": consumer_id,
            "function": consumer_function,
            "task": null,
            "is_running": false
        }

        self.consumers.append(consumer)
        print(f"Added consumer: {consumer_id}")
    }

    // Start the system
    async start() {
        if self.is_running {
            return
        }

        self.is_running = true

        // Start all producers
        for producer in self.producers {
            producer.task = create_task(self.run_producer(producer))
            producer.is_running = true
        }

        // Start all consumers
        for consumer in self.consumers {
            consumer.task = create_task(self.run_consumer(consumer))
            consumer.is_running = true
        }

        print(f"Producer-Consumer system started with {self.producers.length} producers and {self.consumers.length} consumers")
    }

    // Stop the system
    async stop() {
        if not self.is_running {
            return
        }

        self.is_running = false

        // Wait for producers to finish
        for producer in self.producers {
            if producer.task {
                await producer.task
            }
            producer.is_running = false
        }

        // Signal consumers to stop by putting sentinel values
        for consumer in self.consumers {
            await self.buffer.put({"type": "STOP"})
        }

        // Wait for consumers to finish
        for consumer in self.consumers {
            if consumer.task {
                await consumer.task
            }
            consumer.is_running = false
        }

        print("Producer-Consumer system stopped")
    }

    // Producer runner
    async run_producer(producer) {
        try {
            while self.is_running {
                try {
                    // Generate data using producer function
                    let data = await producer.function()

                    if data != null {
                        await self.buffer.put(data, timeout: 5)
                        self.stats.produced += 1
                    } else {
                        // Producer indicates no more data
                        await sleep(0.1)
                    }

                } catch (ProducerError as pe) {
                    log_error("producer_error", {
                        "producer_id": producer.id,
                        "error": pe.message
                    })
                    self.stats.errors += 1
                    await sleep(1)  // Brief pause on error
                }
            }
        } finally {
            print(f"Producer {producer.id} finished")
        }
    }

    // Consumer runner
    async run_consumer(consumer) {
        try {
            while self.is_running {
                try {
                    let data = await self.buffer.get(timeout: 5)

                    if data and data.get("type") == "STOP" {
                        break
                    }

                    if data {
                        await consumer.function(data)
                        self.stats.consumed += 1
                    }

                } catch (QueueEmptyError) {
                    continue  // Timeout waiting for data, check if still running
                } catch (ConsumerError as ce) {
                    log_error("consumer_error", {
                        "consumer_id": consumer.id,
                        "error": ce.message
                    })
                    self.stats.errors += 1
                    await sleep(1)
                }
            }
        } finally {
            print(f"Consumer {consumer.id} finished")
        }
    }

    // Get system statistics
    get_stats() {
        return {
            **self.stats,
            "buffer_size": self.buffer.size(),
            "active_producers": self.producers.filter(p => p.is_running).length,
            "active_consumers": self.consumers.filter(c => c.is_running).length,
            "buffer_utilization": self.buffer.size() / self.buffer._max_size if self.buffer._max_size else 0
        }
    }
}

// Real-world example: Log processing system
async function demo_log_processing() {
    show "🚀 Building a real-time log processing system..."
    
    let log_system = ProducerConsumerSystem(buffer_size: 1000)
    
    // Log file producer
    async function log_file_producer() {
        let log_files = ["app.log", "error.log", "access.log"]
        
        for log_file in log_files {
            try {
                let lines = read_file_lines(log_file)
                for line in lines {
                    when line.strip():
                        return {
                            "type": "log_entry",
                            "source": log_file,
                            "content": line,
                            "timestamp": time.now()
                        }
                }
            } catch (FileNotFoundError) {
                show f"⚠️ Log file not found: {log_file}"
            }
        }
        
        await sleep(1)  // Check for new logs every second
        return null
    }
    
    // Log processor consumer
    async function log_processor(log_entry) {
        when log_entry["type"] == "log_entry":
            let content = log_entry["content"]
            
            // Parse log level
            let level = "INFO"
            when "ERROR" in content:
                level = "ERROR"
            elif "WARN" in content:
                level = "WARN"
            elif "DEBUG" in content:
                level = "DEBUG"
            
            // Extract timestamp and message
            let parts = content.split(" ", 3)
            when len(parts) >= 3:
                let timestamp = parts[0] + " " + parts[1]
                let message = parts[2]
                
                // Store processed log
                store_processed_log({
                    "original_source": log_entry["source"],
                    "level": level,
                    "timestamp": timestamp,
                    "message": message,
                    "processed_at": time.now()
                })
                
                // Alert on errors
                when level == "ERROR":
                    send_alert(f"Error found in {log_entry['source']}: {message}")
    
    // Set up the system
    log_system.add_producer(log_file_producer, "log_reader")
    log_system.add_consumer(log_processor, "log_processor_1")
    log_system.add_consumer(log_processor, "log_processor_2")
    
    // Run for demonstration
    await log_system.start()
    
    // Monitor for 30 seconds
    for i in range(30):
        await sleep(1)
        stats = log_system.get_stats()
        show f"📊 Processed: {stats['consumed']}, Buffer: {stats['buffer_size']}, Errors: {stats['errors']}"
    
    await log_system.stop()
    show "✅ Log processing system demonstration completed"

// Run the demo
run_async(demo_log_processing())
```

### 💡 Learning Checkpoint 3
**🎯 What did we just learn?**
- Thread-safe data structures for concurrent programming
- Producer-Consumer pattern for efficient data processing
- Real-world application: Log processing system
- Performance monitoring and error handling

**🧠 Key Concepts:**
- **Thread Safety**: Protecting shared data from race conditions
- **Locks and Conditions**: Coordination mechanisms for threads
- **Backpressure**: Handling when producers outpace consumers
- **Graceful Degradation**: Maintaining functionality under load

---

## 🌊 Section 4: Real-Time Data Streams and Pipelines

### 🎯 Section Goal
Build professional-grade real-time data processing systems that can handle millions of events per second while maintaining low latency and high reliability.

### 🧠 Understanding Stream Processing

Think of stream processing like a river system:
- **Data flows** like water through interconnected channels
- **Processors** are like water mills that transform the flow
- **Backpressure** prevents flooding downstream
- **Fault tolerance** ensures continuous flow even when parts fail

### 🔧 Building a High-Performance Stream Engine

```sona
think "Let's build a stream processing engine that can handle massive data flows"

class StreamProcessor:
    function __init__(name, max_throughput):
        self.name = name
        self.max_throughput = max_throughput or 10000  # events per second
        self.input_streams = {}
        self.output_streams = {}
        self.processors = []
        self.metrics = StreamMetrics()
        self.is_running = False
        self.rate_limiter = RateLimiter(max_throughput)
        
        show f"🌊 Stream processor '{name}' initialized - Max throughput: {max_throughput} events/sec"
    
    function add_input_stream(name, stream_config):
        self.input_streams[name] = {
            "config": stream_config,
            "buffer": CircularBuffer(stream_config.get("buffer_size", 10000)),
            "reader": None,
            "metrics": StreamMetrics()
        }
        show f"📥 Added input stream: {name}"
    
    function add_output_stream(name, stream_config):
        self.output_streams[name] = {
            "config": stream_config,
            "buffer": CircularBuffer(stream_config.get("buffer_size", 10000)),
            "writer": None,
            "metrics": StreamMetrics()
        }
        show f"📤 Added output stream: {name}"
    
    function add_processor(processor_func, input_streams, output_streams, config):
        processor = {
            "id": generate_id(),
            "function": processor_func,
            "input_streams": input_streams,
            "output_streams": output_streams,
            "config": config or {},
            "metrics": ProcessorMetrics(),
            "state": {}
        }
        
        self.processors.append(processor)
        show f"⚙️ Added processor: {processor['id']}"
        return processor["id"]
    
    async function start():
        when self.is_running:
            return
        
        self.is_running = True
        
        show f"🚀 Starting stream processor: {self.name}"
        
        // Start input stream readers
        for stream_name, stream_info in self.input_streams.items():
            stream_info["reader"] = create_task(
                self.run_input_reader(stream_name, stream_info)
            )
        
        // Start output stream writers
        for stream_name, stream_info in self.output_streams.items():
            stream_info["writer"] = create_task(
                self.run_output_writer(stream_name, stream_info)
            )
        
        // Start processors
        processor_tasks = []
        for processor in self.processors:
            task = create_task(self.run_processor(processor))
            processor_tasks.append(task)
        
        // Start metrics collection
        create_task(self.collect_metrics())
        
        // Start health monitoring
        create_task(self.monitor_health())
        
        show "✅ Stream processor started successfully"
    
    async function run_input_reader(stream_name, stream_info):
        config = stream_info["config"]
        buffer = stream_info["buffer"]
        metrics = stream_info["metrics"]
        
        try {
            while self.is_running {
                // Rate limiting
                await self.rate_limiter.acquire()
                
                // Read data based on stream type
                data = await self.read_from_source(config)
                
                when data:
                    // Add to buffer
                    await buffer.put(data)
                    metrics.record_input(data)
                else:
                    await sleep(0.01)  // Brief pause when no data
                
        } catch (Exception e) {
            log_error(f"Input reader error for {stream_name}", e)
            metrics.record_error(e)
        } finally {
            show f"📥 Input reader stopped: {stream_name}"
        }
    }

    async function run_output_writer(stream_name, stream_info):
        config = stream_info["config"]
        buffer = stream_info["buffer"]
        metrics = stream_info["metrics"]
        
        try {
            while self.is_running {
                // Get data from buffer
                data = await buffer.get(timeout=1)
                
                when data:
                    // Write to destination
                    await self.write_to_destination(config, data)
                    metrics.record_output(data)
                
        } catch (BufferEmptyError):
            continue  // Normal timeout
        } catch (Exception e) {
            log_error(f"Output writer error for {stream_name}", e)
            metrics.record_error(e)
        } finally {
            show f"📤 Output writer stopped: {stream_name}"
        }
    }

    async function run_processor(processor):
        try {
            while self.is_running {
                // Collect input data
                input_data = {}
                for stream_name in processor["input_streams"]:
                    when stream_name in self.input_streams:
                        stream_info = self.input_streams[stream_name]
                        batch = await stream_info["buffer"].get_batch(
                            max_size=processor["config"].get("batch_size", 100),
                            timeout=1
                        )
                        when batch:
                            input_data[stream_name] = batch
                
                when not input_data:
                    continue
                
                // Process data
                start_time = time.now()
                
                try {
                    results = await processor["function"](
                        input_data,
                        processor["config"],
                        processor["state"]
                    )
                    
                    processing_time = time.now() - start_time
                    processor["metrics"].record_processing(processing_time, input_data, results)
                    
                    // Route results to output streams
                    when results:
                        for stream_name, data in results.items():
                            when stream_name in self.output_streams:
                                stream_info = self.output_streams[stream_name]
                                await stream_info["buffer"].put_batch(data)
                
                } catch (Exception pe) {
                    processor["metrics"].record_error(pe)
                    log_error(f"Processor error: {processor['id']}", pe)
                
        } catch (Exception e) {
            log_error(f"Processor runner error: {processor['id']}", e)
        } finally {
            show f"⚙️ Processor stopped: {processor['id']}"
        }
    
    async function read_from_source(config):
        source_type = config.get("type")
        
        when source_type == "kafka":
            return await self.read_from_kafka(config)
        elif source_type == "websocket":
            return await self.read_from_websocket(config)
        elif source_type == "database":
            return await self.read_from_database(config)
        elif source_type == "file":
            return await self.read_from_file(config)
        else:
            raise ValueError(f"Unknown source type: {source_type}")
    
    async function write_to_destination(config, data):
        dest_type = config.get("type")
        
        when dest_type == "kafka":
            await self.write_to_kafka(config, data)
        elif dest_type == "websocket":
            await self.write_to_websocket(config, data)
        elif dest_type == "database":
            await self.write_to_database(config, data)
        elif dest_type == "file":
            await self.write_to_file(config, data)
        else:
            raise ValueError(f"Unknown destination type: {dest_type}")
    
    async function collect_metrics():
        while self.is_running {
            await sleep(10)  // Collect every 10 seconds
            
            // Aggregate metrics from all components
            overall_metrics = {
                "timestamp": time.now(),
                "input_streams": {},
                "output_streams": {},
                "processors": {},
                "system": {
                    "memory_usage": get_memory_usage(),
                    "cpu_usage": get_cpu_usage(),
                    "throughput": self.calculate_throughput()
                }
            }
            
            // Input stream metrics
            for name, stream_info in self.input_streams.items():
                overall_metrics["input_streams"][name] = stream_info["metrics"].get_summary()
            
            // Output stream metrics
            for name, stream_info in self.output_streams.items():
                overall_metrics["output_streams"][name] = stream_info["metrics"].get_summary()
            
            // Processor metrics
            for processor in self.processors:
                overall_metrics["processors"][processor["id"]] = processor["metrics"].get_summary()
            
            self.metrics.record_system_metrics(overall_metrics)
    
    async function monitor_health():
        while self.is_running {
            await sleep(5)  // Check every 5 seconds
            
            // Check for issues
            issues = []
            
            // Check buffer utilization
            for name, stream_info in self.input_streams.items():
                utilization = stream_info["buffer"].utilization()
                when utilization > 0.9:
                    issues.append(f"Input stream {name} buffer near full: {utilization:.1%}")
            
            // Check error rates
            for processor in self.processors:
                error_rate = processor["metrics"].get_error_rate()
                when error_rate > 0.05:  // 5% error rate
                    issues.append(f"Processor {processor['id']} high error rate: {error_rate:.1%}")
            
            // Check throughput
            current_throughput = self.calculate_throughput()
            when current_throughput < self.max_throughput * 0.1:  // Below 10% of capacity
                issues.append(f"Low throughput: {current_throughput:.0f} events/sec")
            
            when issues:
                show "🚨 Health issues detected:"
                for issue in issues:
                    show f"  - {issue}"
            
            // Auto-scaling recommendations
            recommendations = self.get_scaling_recommendations()
            when recommendations:
                show "💡 Scaling recommendations:"
                for rec in recommendations:
                    show f"  - {rec}"
    
    function calculate_throughput():
        # Calculate events per second across all streams
        total_events = 0
        time_window = 60  # 1 minute window
        
        for stream_info in self.input_streams.values():
            total_events += stream_info["metrics"].get_events_in_window(time_window)
        
        return total_events / time_window
    
    function get_scaling_recommendations():
        recommendations = []
        
        # Check if we need more processing power
        for processor in self.processors:
            avg_processing_time = processor["metrics"].get_avg_processing_time()
            when avg_processing_time > 1.0:  # More than 1 second
                recommendations.append(
                    f"Consider optimizing processor {processor['id']} - avg processing time: {avg_processing_time:.2f}s"
                )
        
        # Check if buffers are consistently full
        for name, stream_info in self.input_streams.items():
            avg_utilization = stream_info["buffer"].avg_utilization()
            when avg_utilization > 0.8:
                recommendations.append(
                    f"Consider increasing buffer size for input stream {name}"
                )
        
        return recommendations
}

// Real-world example: E-commerce analytics pipeline
think "Let's build a real-time e-commerce analytics system"

async function demo_ecommerce_analytics() {
    show "🛒 Building real-time e-commerce analytics pipeline..."
    
    # Create stream processor
    analytics_engine = StreamProcessor("ecommerce_analytics", max_throughput=50000)
    
    # Input streams
    analytics_engine.add_input_stream("user_events", {
        "type": "kafka",
        "topic": "user_events",
        "buffer_size": 10000
    })
    
    analytics_engine.add_input_stream("product_catalog", {
        "type": "database",
        "table": "products",
        "poll_interval": 300,  # 5 minutes
        "buffer_size": 1000
    })
    
    analytics_engine.add_input_stream("inventory_updates", {
        "type": "kafka",
        "topic": "inventory",
        "buffer_size": 5000
    })
    
    # Output streams
    analytics_engine.add_output_stream("real_time_dashboard", {
        "type": "websocket",
        "endpoint": "ws://dashboard.ecommerce.com",
        "buffer_size": 1000
    })
    
    analytics_engine.add_output_stream("recommendation_engine", {
        "type": "kafka",
        "topic": "recommendations",
        "buffer_size": 5000
    })
    
    analytics_engine.add_output_stream("inventory_alerts", {
        "type": "kafka",
        "topic": "alerts",
        "buffer_size": 1000
    })
    
    # Processing functions
    async function enrich_user_events(input_data, config, state) {
        user_events = input_data.get("user_events", [])
        products = input_data.get("product_catalog", [])
        
        # Build product lookup
        product_lookup = {}
        for product in products:
            product_lookup[product["id"]] = product
        
        # Enrich events
        enriched_events = []
        for event in user_events:
            enriched = {**event}
            
            when event.get("product_id") in product_lookup:
                product = product_lookup[event["product_id"]]
                enriched.update({
                    "product_name": product["name"],
                    "product_category": product["category"],
                    "product_price": product["price"],
                    "product_brand": product["brand"]
                })
            
            enriched_events.append(enriched)
        
        return {
            "real_time_dashboard": enriched_events,
            "recommendation_engine": enriched_events
        }
    }
    
    async function calculate_real_time_metrics(input_data, config, state) {
        events = input_data.get("real_time_dashboard", [])
        
        # Initialize metrics
        metrics = {
            "timestamp": time.now(),
            "total_events": len(events),
            "revenue": 0,
            "conversion_rate": 0,
            "popular_products": {},
            "user_segments": {},
            "geographic_distribution": {}
        }
        
        # Calculate metrics
        purchase_events = [e for e in events if e.get("event_type") == "purchase"]
        view_events = [e for e in events if e.get("event_type") == "view"]
        
        # Revenue calculation
        metrics["revenue"] = sum(
            event.get("product_price", 0) * event.get("quantity", 1)
            for event in purchase_events
        )
        
        # Conversion rate
        when len(view_events) > 0:
            metrics["conversion_rate"] = len(purchase_events) / len(view_events)
        
        # Popular products
        for event in events:
            product_id = event.get("product_id")
            when product_id:
                metrics["popular_products"][product_id] = \
                    metrics["popular_products"].get(product_id, 0) + 1
        
        # User segments
        for event in events:
            segment = event.get("user_segment", "unknown")
            metrics["user_segments"][segment] = \
                metrics["user_segments"].get(segment, 0) + 1
        
        # Geographic distribution
        for event in events:
            country = event.get("user_country", "unknown")
            metrics["geographic_distribution"][country] = \
                metrics["geographic_distribution"].get(country, 0) + 1
        
        return {"real_time_dashboard": [metrics]}
    }
    
    async function monitor_inventory(input_data, config, state) {
        inventory_updates = input_data.get("inventory_updates", [])
        alerts = []
        
        for update in inventory_updates:
            product_id = update.get("product_id")
            current_stock = update.get("current_stock", 0)
            min_threshold = update.get("min_threshold", 10)
            
            when current_stock <= min_threshold:
                alerts.append({
                    "type": "LOW_STOCK",
                    "product_id": product_id,
                    "current_stock": current_stock,
                    "threshold": min_threshold,
                    "severity": "HIGH" if current_stock == 0 else "MEDIUM",
                    "timestamp": time.now()
                })
        }
        
        return {"inventory_alerts": alerts}
    }
    
    // Add processors
    analytics_engine.add_processor(
        enrich_user_events,
        input_streams=["user_events", "product_catalog"],
        output_streams=["real_time_dashboard", "recommendation_engine"],
        config={"batch_size": 1000}
    )
    
    analytics_engine.add_processor(
        calculate_real_time_metrics,
        input_streams=["real_time_dashboard"],
        output_streams=["real_time_dashboard"],
        config={"batch_size": 500}
    )
    
    analytics_engine.add_processor(
        monitor_inventory,
        input_streams=["inventory_updates"],
        output_streams=["inventory_alerts"],
        config={"batch_size": 100}
    )
    
    # Start the analytics engine
    await analytics_engine.start()
    
    show "✅ E-commerce analytics pipeline started successfully"
    show "📊 Processing user events, calculating metrics, and monitoring inventory..."
    
    # Let it run for demonstration
    await sleep(30)
    
    show "🏁 E-commerce analytics demonstration completed"
}

// Run the demonstration
run_async(demo_ecommerce_analytics())
```

---

## Andre's Concurrency Wisdom

_"Concurrency isn't just about making things faster—it's about building applications that remain responsive and handle real-world complexity gracefully. The patterns you've learned here will help you build systems that can grow from handling dozens of users to millions, all while maintaining reliability and performance."_

### Performance Best Practices

1. **Measure First**: Always profile before optimizing. Don't guess where bottlenecks are.

2. **Choose the Right Pattern**:

    - Use async/await for I/O-bound operations
    - Use worker pools for CPU-intensive tasks
    - Use threading for mixed workloads

3. **Handle Backpressure**: Always have mechanisms to handle when producers outpace consumers.

4. **Design for Failure**: Timeouts, circuit breakers, and graceful degradation are essential.

5. **Monitor Everything**: Concurrent systems need comprehensive observability.

## Hands-On Challenge: Building a Real-Time Trading System

Using the patterns from this chapter, try building a real-time trading system that:

-   Processes market data streams in real-time
-   Executes trading algorithms concurrently
-   Handles thousands of simultaneous user connections
-   Maintains strict data consistency and audit trails

---

**Next Chapter Preview**: Chapter 13 will explore Language Internals and Advanced Optimization, where we'll dive into Sona's compiler, memory management, and performance tuning techniques that will make you a true Sona expert.

---

_Remember: Concurrency is powerful, but with great power comes great responsibility. Always test thoroughly, handle errors gracefully, and never sacrifice correctness for speed._
