# Chapter 12: Concurrency and Parallel Programming

_Mastering Async Operations and Building Responsive, High-Performance Applications_

---

## Andre's Concurrency Philosophy

_"When I was designing Sona's concurrency model, I spent months studying how other languages handle parallel operations. I wanted to give developers the power to write blazingly fast applications without the complexity that usually comes with concurrent programming. This chapter will teach you to think in parallel and build applications that can handle thousands of operations simultaneously."_

### The Concurrency Mindset

```
Sequential vs Concurrent Thinking
┌─────────────────────────────────────────────────────────────┐
│                    Sequential (Traditional)                 │
│  Task A → Task B → Task C → Task D                         │
│  Time: ████████████████████████████████████████████████     │
├─────────────────────────────────────────────────────────────┤
│                    Concurrent (Modern)                      │
│  Task A ████████                                           │
│  Task B    ████████                                        │
│  Task C        ████████                                    │
│  Task D            ████████                                │
│  Time: ████████████████████                                │
└─────────────────────────────────────────────────────────────┘
```

## Learning Objectives

By the end of this chapter, you will:

-   [ ] Master async/await patterns for non-blocking operations
-   [ ] Build concurrent web servers that handle thousands of requests
-   [ ] Implement worker pools for CPU-intensive tasks
-   [ ] Design thread-safe data structures and communication patterns
-   [ ] Handle synchronization, locks, and race conditions
-   [ ] Build real-time data processing pipelines
-   [ ] Optimize applications for multi-core systems
-   [ ] Debug and profile concurrent applications

---

## Section 1: Foundations of Async Programming

### Understanding Sona's Async Model

```sona
// Basic async/await patterns in Sona
async func fetch_user_data(user_id) {
    // Multiple async operations can run concurrently
    let user_profile = fetch_user_profile(user_id)
    let user_posts = fetch_user_posts(user_id)
    let user_followers = fetch_user_followers(user_id)

    // Wait for all operations to complete
    let results = await all([user_profile, user_posts, user_followers])

    return {
        "profile": results[0],
        "posts": results[1],
        "followers": results[2]
    }
}

// Advanced async control flow
async func process_user_batch(user_ids) {
    let results = []
    let errors = []

    // Process users in batches to avoid overwhelming the API
    let batch_size = 10

    for batch_start in range(0, user_ids.length, batch_size) {
        let batch_end = min(batch_start + batch_size, user_ids.length)
        let batch_ids = user_ids[batch_start:batch_end]

        // Process batch concurrently
        let batch_tasks = batch_ids.map(user_id =>
            fetch_user_data(user_id).catch(error => {
                errors.append({"user_id": user_id, "error": error})
                return null
            })
        )

        let batch_results = await all(batch_tasks)
        results.extend(batch_results.filter(result => result != null))

        // Rate limiting between batches
        if batch_end < user_ids.length {
            await sleep(0.1)  // 100ms delay
        }
    }

    return {
        "results": results,
        "errors": errors,
        "processed_count": results.length,
        "error_count": errors.length
    }
}
```

### Building a Professional Async Task Manager

```sona
// Comprehensive async task management system
class AsyncTaskManager {
    running_tasks: {}
    completed_tasks: {}
    failed_tasks: {}
    task_queue: Queue
    max_concurrent: int

    constructor(max_concurrent = 100) {
        self.running_tasks = {}
        self.completed_tasks = {}
        self.failed_tasks = {}
        self.task_queue = Queue()
        self.max_concurrent = max_concurrent
        self.current_running = 0
        self.task_counter = 0

        // Start task processor
        self.start_task_processor()
    }

    // Submit a task for async execution
    async submit_task(task_function, args = [], kwargs = {}, metadata = {}) {
        self.task_counter += 1
        let task_id = f"task_{self.task_counter}"

        let task = {
            "id": task_id,
            "function": task_function,
            "args": args,
            "kwargs": kwargs,
            "metadata": metadata,
            "created_at": time.now(),
            "status": "queued",
            "result": null,
            "error": null
        }

        await self.task_queue.put(task)
        print(f"Task submitted: {task_id}")

        return task_id
    }

    // Get task status and result
    get_task_status(task_id) {
        if task_id in self.running_tasks {
            return {
                "status": "running",
                "task": self.running_tasks[task_id],
                "progress": self.get_task_progress(task_id)
            }
        } else if task_id in self.completed_tasks {
            return {
                "status": "completed",
                "task": self.completed_tasks[task_id]
            }
        } else if task_id in self.failed_tasks {
            return {
                "status": "failed",
                "task": self.failed_tasks[task_id]
            }
        } else {
            return {
                "status": "not_found",
                "task": null
            }
        }
    }

    // Wait for a specific task to complete
    async wait_for_task(task_id, timeout = null) {
        let start_time = time.now()

        while true {
            let status = self.get_task_status(task_id)

            if status.status in ["completed", "failed"] {
                return status
            }

            if timeout and (time.now() - start_time) > timeout {
                throw TimeoutError(f"Task {task_id} did not complete within {timeout} seconds")
            }

            await sleep(0.1)  // Check every 100ms
        }
    }

    // Main task processing loop
    async start_task_processor() {
        while true {
            try {
                // Wait for available slot and task
                while self.current_running >= self.max_concurrent {
                    await sleep(0.01)
                }

                let task = await self.task_queue.get()
                if task {
                    await self.execute_task(task)
                }

            } catch (processor_error) {
                log_error("task_processor_error", {
                    "error": processor_error.message
                })
                await sleep(1)  // Brief pause before retrying
            }
        }
    }

    // Execute individual task
    async execute_task(task) {
        task.status = "running"
        task.started_at = time.now()
        self.running_tasks[task.id] = task
        self.current_running += 1

        try {
            print(f"Executing task: {task.id}")

            // Execute the task function with provided arguments
            let result = await task.function(*task.args, **task.kwargs)

            // Task completed successfully
            task.status = "completed"
            task.result = result
            task.completed_at = time.now()
            task.execution_time = task.completed_at - task.started_at

            self.completed_tasks[task.id] = task

            print(f"Task completed: {task.id} in {task.execution_time:.2f}s")

        } catch (task_error) {
            // Task failed
            task.status = "failed"
            task.error = {
                "message": task_error.message,
                "type": task_error.constructor.name,
                "traceback": task_error.traceback
            }
            task.failed_at = time.now()
            task.execution_time = task.failed_at - task.started_at

            self.failed_tasks[task.id] = task

            log_error("task_execution_failed", {
                "task_id": task.id,
                "error": task_error.message,
                "execution_time": task.execution_time
            })

        } finally {
            // Cleanup
            delete self.running_tasks[task.id]
            self.current_running -= 1
        }
    }

    // Get overall statistics
    get_statistics() {
        return {
            "running_tasks": self.current_running,
            "queued_tasks": self.task_queue.size(),
            "completed_tasks": self.completed_tasks.length,
            "failed_tasks": self.failed_tasks.length,
            "max_concurrent": self.max_concurrent,
            "total_processed": self.completed_tasks.length + self.failed_tasks.length
        }
    }

    // Submit multiple tasks and wait for all to complete
    async submit_and_wait_all(task_definitions, timeout = null) {
        let task_ids = []

        // Submit all tasks
        for task_def in task_definitions {
            let task_id = await self.submit_task(
                task_def.function,
                task_def.get("args", []),
                task_def.get("kwargs", {}),
                task_def.get("metadata", {})
            )
            task_ids.append(task_id)
        }

        // Wait for all tasks to complete
        let results = []
        for task_id in task_ids {
            let status = await self.wait_for_task(task_id, timeout)
            results.append(status)
        }

        return results
    }
}
```

---

## Section 2: Worker Pools and CPU-Intensive Tasks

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
```

---

## Section 4: Real-Time Data Processing

### Building a Stream Processing Engine

```sona
// Advanced stream processing system
class StreamProcessor {
    input_streams: {}
    output_streams: {}
    processors: []
    is_running: bool

    constructor() {
        self.input_streams = {}
        self.output_streams = {}
        self.processors = []
        self.is_running = false
        self.metrics = StreamMetrics()
    }

    // Register input stream
    register_input_stream(name, stream_source) {
        self.input_streams[name] = stream_source
        print(f"Registered input stream: {name}")
    }

    // Register output stream
    register_output_stream(name, stream_sink) {
        self.output_streams[name] = stream_sink
        print(f"Registered output stream: {name}")
    }

    // Add processing stage
    add_processor(processor_function, input_streams, output_streams, config = {}) {
        let processor = {
            "id": generate_processor_id(),
            "function": processor_function,
            "input_streams": input_streams,
            "output_streams": output_streams,
            "config": config,
            "metrics": ProcessorMetrics()
        }

        self.processors.append(processor)
        print(f"Added processor: {processor.id}")
        return processor.id
    }

    // Start stream processing
    async start() {
        if self.is_running {
            return
        }

        self.is_running = true

        // Start input streams
        for stream_name in self.input_streams {
            let stream = self.input_streams[stream_name]
            await stream.start()
        }

        // Start processors
        let processor_tasks = []
        for processor in self.processors {
            let task = create_task(self.run_processor(processor))
            processor_tasks.append(task)
        }

        # Start metrics collection
        create_task(self.collect_metrics())

        print("Stream processing engine started")

        # Wait for all processors
        await gather(*processor_tasks)
    }

    // Stop stream processing
    async stop() {
        self.is_running = false

        # Stop input streams
        for stream_name in self.input_streams {
            let stream = self.input_streams[stream_name]
            await stream.stop()
        }

        print("Stream processing engine stopped")
    }

    // Run individual processor
    async run_processor(processor) {
        while self.is_running {
            try {
                # Collect data from input streams
                let input_data = {}
                for stream_name in processor.input_streams {
                    if stream_name in self.input_streams {
                        let stream = self.input_streams[stream_name]
                        let data = await stream.get_next_batch(timeout: 1)
                        if data {
                            input_data[stream_name] = data
                }

                if input_data.length == 0 {
                    continue  # No data available
                }

                # Process data
                let start_time = time.now()
                let results = await processor.function(input_data, processor.config)
                let processing_time = time.now() - start_time

                # Update metrics
                processor.metrics.record_processing(processing_time, input_data, results)

                # Send results to output streams
                if results {
                    for stream_name in processor.output_streams {
                        if stream_name in self.output_streams {
                            let stream = self.output_streams[stream_name]
                            await stream.send_batch(results.get(stream_name, []))
                        }
                }

            } catch (processing_error) {
                log_error("stream_processor_error", {
                    "processor_id": processor.id,
                    "error": processing_error.message
                })
                processor.metrics.record_error(processing_error)
                await sleep(1)  # Brief pause on error
            }
        }
    }

    # Metrics collection
    async collect_metrics() {
        while self.is_running {
            await sleep(10)  # Collect every 10 seconds

            let overall_metrics = {
                "timestamp": time.now(),
                "processors": {}
            }

            for processor in self.processors {
                overall_metrics.processors[processor.id] = processor.metrics.get_summary()
            }

            self.metrics.record_overall_metrics(overall_metrics)
        }
    }
}

# Stream processing example: Real-time analytics
class RealTimeAnalytics {
    stream_processor: StreamProcessor

    constructor() {
        self.stream_processor = StreamProcessor()
        self.setup_streams()
    }

    setup_streams() {
        # Input: Web events stream
        let events_stream = WebEventStream("http://events.example.com/stream")
        self.stream_processor.register_input_stream("events", events_stream)

        # Input: User data stream
        let users_stream = DatabaseStream("users", poll_interval: 5)
        self.stream_processor.register_input_stream("users", users_stream)

        # Output: Analytics dashboard
        let dashboard_stream = DashboardStream("ws://dashboard.example.com")
        self.stream_processor.register_output_stream("dashboard", dashboard_stream)

        # Output: Alerting system
        let alerts_stream = AlertStream("http://alerts.example.com/webhook")
        self.stream_processor.register_output_stream("alerts", alerts_stream)

        # Processing stages
        self.stream_processor.add_processor(
            self.enrich_events,
            input_streams: ["events", "users"],
            output_streams: ["enriched_events"]
        )

        self.stream_processor.add_processor(
            self.calculate_metrics,
            input_streams: ["enriched_events"],
            output_streams: ["dashboard"]
        )

        self.stream_processor.add_processor(
            self.detect_anomalies,
            input_streams: ["enriched_events"],
            output_streams: ["alerts"]
        )
    }

    # Processing functions
    async func enrich_events(input_data, config) {
        let events = input_data.get("events", [])
        let users = input_data.get("users", [])

        # Create user lookup table
        let user_lookup = {}
        for user in users {
            user_lookup[user.id] = user
        }

        # Enrich events with user data
        let enriched_events = []
        for event in events {
            let enriched_event = {**event}

            if event.user_id in user_lookup {
                let user = user_lookup[event.user_id]
                enriched_event.user_name = user.name
                enriched_event.user_segment = user.segment
                enriched_event.user_created_at = user.created_at
            }

            enriched_events.append(enriched_event)
        }

        return {"enriched_events": enriched_events}
    }

    async func calculate_metrics(input_data, config) {
        let events = input_data.get("enriched_events", [])

        # Calculate various metrics
        let metrics = {
            "total_events": events.length,
            "unique_users": set(event.user_id for event in events).length,
            "events_by_type": {},
            "events_by_segment": {},
            "average_session_duration": 0
        }

        # Event type breakdown
        for event in events {
            let event_type = event.event_type
            metrics.events_by_type[event_type] = metrics.events_by_type.get(event_type, 0) + 1
        }

        # User segment breakdown
        for event in events {
            let segment = event.get("user_segment", "unknown")
            metrics.events_by_segment[segment] = metrics.events_by_segment.get(segment, 0) + 1
        }

        # Session duration calculation
        let session_durations = []
        let sessions = group_events_by_session(events)
        for session in sessions {
            if session.length > 1 {
                let duration = session[-1].timestamp - session[0].timestamp
                session_durations.append(duration)
            }
        }

        if session_durations.length > 0 {
            metrics.average_session_duration = sum(session_durations) / session_durations.length
        }

        return {"dashboard": [metrics]}
    }

    async func detect_anomalies(input_data, config) {
        let events = input_data.get("enriched_events", [])
        let alerts = []

        # Detect suspicious activity patterns
        let user_event_counts = {}
        for event in events {
            let user_id = event.user_id
            user_event_counts[user_id] = user_event_counts.get(user_id, 0) + 1
        }

        # Alert on users with excessive activity
        for user_id in user_event_counts {
            if user_event_counts[user_id] > 100 {  # Threshold
                alerts.append({
                    "type": "EXCESSIVE_ACTIVITY",
                    "user_id": user_id,
                    "event_count": user_event_counts[user_id],
                    "severity": "HIGH",
                    "timestamp": time.now()
                })
            }
        }

        # Detect unusual error rates
        let error_events = events.filter(e => e.event_type == "error")
        let error_rate = error_events.length / events.length if events.length > 0 else 0

        if error_rate > 0.05 {  # 5% error rate threshold
            alerts.append({
                "type": "HIGH_ERROR_RATE",
                "error_rate": error_rate,
                "total_events": events.length,
                "error_events": error_events.length,
                "severity": "CRITICAL",
                "timestamp": time.now()
            })
        }

        return {"alerts": alerts}
    }

    async start() {
        await self.stream_processor.start()
    }

    async stop() {
        await self.stream_processor.stop()
    }
}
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
