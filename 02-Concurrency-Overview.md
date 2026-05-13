# 02-Concurrency-Overview: Concurrent Systems Engineering in Java

**Keywords:** Java Concurrency, Multithreading, Parallelism, JVM Threads, Virtual Threads, Thread Lifecycle, Synchronization, ExecutorService, Thread Pools, Java Memory Model, Happens-Before, CAS, Atomic Operations, Race Conditions, Context Switching, CPU Scheduling, Lock-Free Programming, Scalability, ForkJoinPool, CompletableFuture, Backpressure, Reactive Systems

---

# 🔍 Introduction

Modern software systems are fundamentally concurrent.

Today’s applications must simultaneously handle:

- thousands of HTTP requests
- database operations
- distributed messaging
- asynchronous pipelines
- streaming workloads
- background jobs
- event-driven systems
- real-time communication

Without concurrency, modern systems would spend most of their lifetime:

```text
Waiting
```

instead of:

```text
Executing
```

As CPU clock speed improvements slowed due to physical limitations, modern performance scaling shifted toward:

```text
Multi-Core Parallelism
```

Java was designed with concurrency built directly into the language and runtime from the beginning.

This makes Java one of the most powerful ecosystems for:

- scalable backend systems
- distributed infrastructure
- low-latency services
- reactive systems
- high-throughput networking
- enterprise concurrency

However, concurrency introduces an entirely different category of complexity:

```text
Non-Deterministic Execution
```

Execution order becomes unpredictable.

Memory visibility becomes uncertain.

Shared state becomes dangerous.

Correctness becomes harder than raw functionality.

Understanding concurrency deeply is one of the biggest transitions from:

```text
Application Programming → Systems Engineering
```

---

# 🧠 What Concurrency Actually Means

Concurrency and parallelism are often treated as identical.

They are NOT the same.

Understanding the distinction is critical for architecture design.

---

# ⚡ Concurrency

Concurrency means:

```text
Managing multiple tasks at the same time
```

even if they are not physically executing simultaneously.

Example:

```text
Task A starts
Task B starts
Task A resumes
Task C executes
Task B resumes
```

Tasks are:

- interleaved
- coordinated
- scheduled

Concurrency focuses on:

- responsiveness
- coordination
- task management
- efficient waiting
- scalability structure

Example:

```text
One Event Loop handling 10000 sockets
```

on a single CPU core.

---

# 🚀 Parallelism

Parallelism means:

```text
Executing multiple tasks literally at the same instant
```

This requires:

- multiple CPU cores
- multiple hardware execution units

Example:

```text
CPU Core 1 → Task A
CPU Core 2 → Task B
CPU Core 3 → Task C
```

Parallelism focuses on:

- throughput
- computational speed
- CPU utilization
- workload distribution

---

# 🧠 Critical Distinction

```text
Concurrency = Structure
Parallelism = Execution
```

A system may be:

- concurrent without parallelism
- parallel without sophisticated concurrency
- both concurrent and parallel

Modern Java systems usually aim for both.

---

# 🏗️ The JVM Thread Model

Java concurrency is primarily built around:

```java
Thread
```

A Java thread represents an independent execution path inside the JVM.

Each thread contains:

- its own call stack
- program counter
- execution state
- local variables

Threads share:

- heap memory
- class metadata
- static fields
- native resources

---

# 🧩 JVM Shared Memory Architecture

```text
               JVM PROCESS
┌────────────────────────────────┐
│              Heap              │
│      Shared Across Threads     │
└────────────────────────────────┘
          ↑                ↑
      Thread A         Thread B
      ┌────────┐       ┌────────┐
      │ Stack  │       │ Stack  │
      └────────┘       └────────┘
```

This shared-memory architecture is both:

- extremely powerful
- extremely dangerous

Most concurrency bugs originate from shared mutable state.

---

# 🧵 Platform Threads

Historically, Java threads map directly to:

```text
OS Kernel Threads
```

This is known as:

```text
1:1 Thread Mapping
```

Characteristics:

- heavyweight
- OS-managed
- expensive context switching
- large memory overhead

Each platform thread typically allocates:

```text
~1MB stack memory
```

outside the JVM heap.

---

# ⚠️ Why Threads Are Expensive

Threads are NOT free.

Each thread requires:

- stack memory
- scheduler coordination
- CPU cache synchronization
- kernel management
- context switching overhead

Too many threads create:

- scheduler pressure
- cache invalidation
- throughput collapse
- memory exhaustion

This is why:

```text
More Threads ≠ More Performance
```

---

# ⚡ Context Switching

The operating system rapidly switches CPU execution between threads.

This process is called:

```text
Context Switching
```

The CPU must save:

- registers
- stack pointers
- execution state
- instruction position

before switching execution.

Excessive context switching causes:

- CPU waste
- cache misses
- latency spikes
- throughput degradation

---

# 🧬 Virtual Threads (Project Loom)

One of the largest changes in Java concurrency arrived with:

```text
Virtual Threads
```

introduced in Java 21.

Traditional threads are:

```text
OS-managed heavyweight threads
```

Virtual threads are:

```text
JVM-managed lightweight threads
```

---

# ⚡ M:N Scheduling Model

Virtual Threads use:

```text
M:N Mapping
```

Meaning:

```text
Millions of Virtual Threads
          ↓
Small Pool of Carrier Threads
```

Benefits:

- massive scalability
- tiny memory footprint
- simplified async programming
- blocking-style code with scalable execution

Example:

```java
Thread.startVirtualThread(() -> {
    handleRequest();
});
```

This fundamentally changes server architecture design.

---

# ⚠️ Why Concurrency Is Hard

Concurrency introduces:

```text
Non-Determinism
```

Execution order becomes unpredictable.

Example:

```java
counter++;
```

This appears atomic.

It is NOT.

Internally:

```text
1. Read counter
2. Increment value
3. Write result
```

Two simultaneous threads may overwrite each other.

Result:

```text
Race Condition
```

---

# ⚠️ Core Concurrency Problems

---

# ❌ 1. Race Conditions

Occurs when multiple threads modify shared state simultaneously.

Example:

```java
balance = balance - 100;
```

Without synchronization:

- corrupted state
- inconsistent values
- lost updates

may occur.

---

# ❌ 2. Visibility Problems

One thread modifies memory.

Another thread may NOT immediately see the update.

Reason:

- CPU cache layers
- compiler optimizations
- instruction reordering

Example:

```java
volatile boolean running = true;
```

Without `volatile`, another thread may never observe updates.

---

# ❌ 3. Deadlocks

Occurs when threads wait forever on each other.

Example:

```text
Thread A holds Lock 1
Waiting for Lock 2

Thread B holds Lock 2
Waiting for Lock 1
```

Result:

```text
System Freeze
```

---

# ❌ 4. Starvation

A thread never receives sufficient CPU time or lock access because other threads dominate resources.

---

# ❌ 5. Livelock

Threads remain active but continuously react to each other without making progress.

Unlike deadlock:

```text
Threads are moving
But accomplishing nothing
```

---

# ⚡ Thread Lifecycle

Java threads transition through several execution states.

---

# 🧩 Thread States

| State | Meaning |
|---|---|
| `NEW` | Thread created but not started |
| `RUNNABLE` | Eligible for CPU execution |
| `BLOCKED` | Waiting for monitor lock |
| `WAITING` | Waiting indefinitely |
| `TIMED_WAITING` | Waiting with timeout |
| `TERMINATED` | Execution completed |

---

# 🧠 Lifecycle Visualization

```text
NEW
 ↓
RUNNABLE
 ↓
RUNNING
 ↓
BLOCKED / WAITING
 ↓
RUNNABLE
 ↓
TERMINATED
```

---

# ⚡ CPU-Bound vs I/O-Bound Work

One of the most important concurrency distinctions.

---

# 🔥 CPU-Bound Tasks

Limited primarily by computation.

Examples:

- encryption
- AI inference
- compression
- image processing
- scientific calculations

Optimal thread count is usually near:

```text
CPU Core Count
```

---

# 🌐 I/O-Bound Tasks

Limited primarily by waiting.

Examples:

- database queries
- HTTP calls
- disk access
- network operations

Threads spend most time blocked.

More concurrency may improve throughput because many threads remain idle waiting for I/O.

---

# 🧩 Blocking vs Non-Blocking Systems

---

# 🔒 Blocking Model

```text
Thread waits for operation completion
```

Simple but less scalable.

---

# ⚡ Non-Blocking Model

```text
Thread continues doing other work
```

Significantly better scalability under massive concurrency.

Frameworks like:

- Netty
- Vert.x
- reactive systems

heavily rely on non-blocking execution.

---

# 🛡️ Strategies for Thread Safety

Concurrency safety follows a hierarchy.

---

# 🥇 1. Immutability

The safest strategy.

If state never changes:

```text
No synchronization required
```

Immutable objects are naturally thread-safe.

Examples:

- `String`
- Java Records
- immutable DTOs

---

# 🧵 2. Thread Confinement

Keep data isolated to a single thread.

Examples:

- `ThreadLocal`
- actor systems
- event-loop ownership

---

# 🔒 3. Synchronization

Use locks to guarantee exclusive access.

Example:

```java
synchronized(lock) {
    counter++;
}
```

Guarantees:

- mutual exclusion
- visibility
- ordering

---

# ⚡ 4. Atomic Operations

Use lock-free atomic primitives.

Example:

```java
AtomicInteger counter =
        new AtomicInteger();

counter.incrementAndGet();
```

Uses hardware-level:

```text
CAS (Compare-And-Swap)
```

operations internally.

---

# ⚡ synchronized and Intrinsic Locks

Every Java object contains an intrinsic monitor.

Example:

```java
synchronized(this)
```

acquires the object's monitor lock.

Benefits:

- simple
- reliable
- integrated with JVM memory semantics

Costs:

- contention
- blocking
- possible deadlocks

---

# ⚡ volatile

Ensures memory visibility.

Example:

```java
volatile boolean running;
```

Guarantees:

- latest value visibility
- reduced instruction reordering

BUT:

```text
volatile does NOT guarantee atomicity
```

---

# ⚡ Locks API

More advanced than `synchronized`.

Example:

```java
ReentrantLock lock =
        new ReentrantLock();
```

Advantages:

- timeout support
- fairness policies
- interruptible locking
- advanced coordination

---

# ⚡ ReadWriteLock

Optimized for read-heavy systems.

Allows:

- multiple concurrent readers
- exclusive writers

Useful for:

- caches
- configuration systems
- metadata stores

---

# 🧠 The Java Memory Model (JMM)

The Java Memory Model defines:

```text
How memory visibility and ordering behave across threads
```

This is one of the deepest concurrency topics.

The JMM governs:

- visibility
- ordering
- synchronization semantics
- happens-before guarantees

Without the JMM:

```text
Correct multithreaded programming would be impossible
```

---

# ⚡ Happens-Before Relationship

Critical JMM rule.

If:

```text
Operation A happens-before Operation B
```

then:

```text
B is guaranteed to observe A
```

Established through:

- `synchronized`
- `volatile`
- lock release/acquire
- thread start/join
- atomic operations

---

# ⚖️ The Laws of Scalability

---

# 📉 Amdahl’s Law

System speedup is limited by the sequential portion of the program.

Example:

If 10% of a workload is sequential:

```text
Maximum Speedup = 10x
```

regardless of core count.

---

# 📉 Universal Scalability Law

Adds two real-world limitations:

- contention
- coherency costs

At scale:

- cache synchronization overhead
- shared resource contention

can reduce throughput.

Beyond a point:

```text
More Threads → Worse Performance
```

---

# 🚀 Executor Framework

Modern Java rarely creates raw threads directly.

Instead:

```java
ExecutorService
```

manages execution.

This separates:

```text
Task Submission
```

from:

```text
Thread Management
```

---

# 🧩 Example

```java
ExecutorService executor =
        Executors.newFixedThreadPool(4);

executor.submit(() -> {
    System.out.println("Task");
});
```

Benefits:

- thread reuse
- centralized scheduling
- lifecycle management
- reduced allocation overhead
- better scalability

---

# ⚡ Thread Pools

Thread pools solve:

```text
Constant Thread Creation
```

Pools reuse worker threads.

---

# 🧠 Common Pool Types

| Pool | Purpose |
|---|---|
| Fixed Pool | Stable thread count |
| Cached Pool | Dynamic expansion |
| Scheduled Pool | Delayed/repeating tasks |
| ForkJoinPool | Recursive parallel workloads |

---

# ⚡ ForkJoinPool

Designed for divide-and-conquer computation.

Core model:

```text
Split Large Task
       ↓
Parallel Subtasks
```

Uses:

```text
Work-Stealing
```

Idle threads steal tasks from busy workers.

This powers:

- parallel streams
- recursive parallelism
- many modern frameworks

---

# 🚀 CompletableFuture

Introduced asynchronous composition.

Example:

```java
CompletableFuture.supplyAsync(() ->
        loadData()
).thenApply(data ->
        process(data)
);
```

Benefits:

- async pipelines
- functional composition
- non-blocking coordination
- improved readability

---

# 🧠 Lock-Free and Wait-Free Thinking

Modern high-performance systems increasingly avoid locks.

Instead they use:

- CAS operations
- atomic variables
- immutable data
- ring buffers
- actor models

Goal:

```text
Reduce Contention
```

This philosophy powers:

- Disruptor
- Aeron
- ultra-low-latency systems

---

# 🏗️ Modern Concurrency Architecture

Typical scalable pipeline:

```text
Incoming Requests
        ↓
Event Loop
        ↓
Task Queue
        ↓
Worker Pool
        ↓
Business Logic
        ↓
Async Response
```

Large systems combine:

- thread pools
- async pipelines
- event loops
- reactive streams
- lock-free structures
- backpressure systems

---

# ⚠️ Common Concurrency Anti-Patterns

---

# ❌ Shared Mutable State Everywhere

Most concurrency bugs originate from:

```text
Too Much Shared State
```

Prefer:

```text
Immutability
```

whenever possible.

---

# ❌ Excessive Locking

Too many locks create:

- contention
- throughput collapse
- deadlocks

---

# ❌ Blocking Inside Async Systems

Blocking calls inside event loops destroy scalability.

Classic mistake:

```java
Thread.sleep()
```

inside reactive pipelines.

---

# ❌ Ignoring Thread Safety

Many standard classes are NOT thread-safe.

Examples:

- `ArrayList`
- `HashMap`
- `SimpleDateFormat`

---

# ❌ Creating Threads Per Request

Dangerous under scale.

Causes:

- thread explosion
- memory exhaustion
- scheduler collapse

---

# 🚀 Real-World Relevance

Concurrency powers:

- backend infrastructure
- distributed systems
- reactive frameworks
- messaging brokers
- cloud-native systems
- databases
- streaming platforms
- high-frequency trading

Understanding concurrency deeply enables:

- scalable systems
- predictable systems
- resilient systems
- low-latency architectures

---

# 🔗 Related Deep Dives

Continue exploring:

- [[02-Thread-Pool-Mechanics]]
- [[02-ExecutorService-Internals]]
- [[02-Java-Memory-Model]]
- [[01-NIO-Selector-Architecture]]
- [[04-Event-Loop-Design]]
- [[04-Backpressure-Strategies]]

---

# 💬 Final Thought

Concurrency is NOT primarily about:

```text
Running More Threads
```

It is about:

```text
Coordinating Work Safely and Efficiently
```

Most developers learn:

- thread syntax
- APIs
- executors
- synchronization keywords

Far fewer truly understand:

- memory visibility
- cache coherency
- scheduling mechanics
- contention costs
- synchronization overhead
- scalability limits
- lock-free architecture

That understanding is what separates:

```text
Application Development → Concurrent Systems Engineering
```

---