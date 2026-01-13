
# Java Multithreading Questions
---
Multithreading allows multiple threads to execute concurrently to improve CPU utilization. Java provides Thread class, Runnable interface, synchronization, and high-level concurrency APIs to manage threads safely.

---

## 1. What is Multitasking?

Multitasking is a feature of an operating system that allows multiple tasks or programs to appear to run at the same time.  
In reality, the CPU executes only **one task at a time**, but it switches between tasks very quickly, creating the illusion of parallel execution.

This technique is called **time-sharing**.

### Real-life Example:
- Listening to music 
- Browsing the internet 
- Downloading a file 

All appear to work simultaneously.

---

## 2. Types of Multitasking

### 1. Process-based Multitasking
- Each task is a **separate process**
- Each process has its **own memory**
- Processes are heavyweight

**Example:**
- Running VS Code and Google Chrome at the same time

---

### 2. Thread-based Multitasking
- Each task is a **thread**
- Threads run inside the **same process**
- Threads share memory
- Lightweight and faster

**Example:**
- Multiple tabs in Chrome
- Multiple test cases running in parallel

---

## 3. What is Multithreading?

Multithreading is a **special form of multitasking** where multiple threads execute concurrently within a **single process**.

> Multithreading allows a single program to perform multiple tasks simultaneously by using multiple threads that share the same memory.

---

## 4. Difference Between Multitasking and Multithreading

| Multitasking | Multithreading |
|--------------|---------------|
| OS-level concept | Program-level concept |
| Multiple processes | Multiple threads |
| Heavyweight | Lightweight |
| Slow communication | Fast communication |

---

## 5. Which is Better: Process-based or Thread-based Multitasking?

**Thread-based multitasking is better** because:

1. Threads share the same memory → less memory usage  
2. Context switching is faster  
3. Communication between threads is easier  
4. Performance is better  

That’s why **Java focuses heavily on multithreading**.

---

## 6. What is a Process?

A process is a **program in execution**.

### Example:
- When you run Chrome, it becomes a process
- Each process contains at least one thread

---

## 7. What is a Thread?

A thread is the **smallest unit of execution** within a process.  
It is also called a **lightweight process**.

### Characteristics:
- Threads share:
  - Heap memory
  - Code
- Threads have:
  - Their own stack
  - Program counter

---

## 8. What is the Main Thread?

- Every Java program has **at least one thread**
- This is the **main thread**
- It is created by the JVM
- It executes the `main()` method

### Example:
```java
System.out.println(Thread.currentThread().getName());
````

**Output:**

```
main
```

---

## 9. Types of Threads in Java

### 1. User Thread

* Created by developers
* JVM waits for user threads to finish
* Main thread is a user thread

### 2. Daemon Thread

* Runs in background
* Low priority
* JVM does NOT wait for daemon threads

**Example:**

* Garbage Collector

---

## 10. What is a Daemon Thread?

A daemon thread provides background services to user threads.

### Key Points:

* JVM exits when all user threads finish
* Daemon threads stop automatically
* Used for housekeeping tasks

---

## 11. How Many Ways to Create Threads in Java?

There are **two ways**:

1. Extending `Thread` class
2. Implementing `Runnable` interface

---

## 12. Creating Thread by Extending Thread Class

```java
class MyThread extends Thread {
    public void run() {
        System.out.println("Thread is running");
    }
}

public class Main {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.start();
    }
}
```

### Explanation:

* `run()` contains the task
* `start()` creates a new thread
* JVM internally calls `run()`

---

## 13. Creating Thread by Implementing Runnable Interface (Recommended)

```java
class MyTask implements Runnable {
    public void run() {
        System.out.println("Thread is running");
    }
}

public class Main {
    public static void main(String[] args) {
        Thread t = new Thread(new MyTask());
        t.start();
    }
}
```

---

## 14. Why Runnable is Better Than Thread? (Very Important)

Runnable is better because:

1. Supports multiple inheritance
2. Better object-oriented design
3. Separates task from thread
4. More flexible


> Runnable is preferred because it follows composition over inheritance.

---

## 15. Thread Lifecycle (States of Thread)

A thread can be in one of the following states:

1. **New** – Thread created but not started
2. **Runnable** – Ready to run
3. **Blocked** – Waiting for lock
4. **Waiting** – Waiting indefinitely
5. **Timed Waiting** – Waiting for a specific time
6. **Terminated** – Execution finished

---

## 16. Why Multithreading is Important in Java?

* Improves performance
* Better CPU utilization
* Faster response time
* Used in:

  * Web servers
  * Games
  * Banking applications
  * Real-time systems

---

> Multithreading in Java allows concurrent execution of multiple threads within a single process, improving performance, responsiveness, and efficient resource utilization.

---

## 11. How to set the name of a thread?

In Java, every thread has a name. By default, JVM assigns names like `Thread-0`, `Thread-1`, etc.
We can change this name using the `setName()` method of the `Thread` class.

### Why naming a thread is useful?

* Helps in **debugging**
* Helps to **identify threads in logs**
* Improves **readability of multithreaded programs**

### Syntax

```java
threadObject.setName("MyThread");
```

### Example

```java
class MyThread extends Thread {
    public void run() {
        System.out.println("Running thread: " + getName());
    }

    public static void main(String[] args) {
        MyThread t1 = new MyThread();
        t1.setName("Worker-1");
        t1.start();
    }
}
```

### Output

```
Running thread: Worker-1
```

---

## 12. What is thread priority?

Thread priority decides **which thread gets more CPU time** when multiple threads are ready to run.

### Priority Range

* Minimum priority → `1`
* Normal priority → `5` (default)
* Maximum priority → `10`

### Predefined Constants

```java
Thread.MIN_PRIORITY   // 1
Thread.NORM_PRIORITY  // 5
Thread.MAX_PRIORITY   // 10
```

### Important Points

* Priority is a **hint to JVM**, not a guarantee
* Actual execution depends on **OS and JVM scheduler**

### Example

```java
Thread t = new Thread();
t.setPriority(Thread.MAX_PRIORITY);
```

---

## 13. How does deadlock play an important role in multithreading?

### What is Deadlock?

Deadlock is a situation where **two or more threads are waiting for each other forever**, and none of them can proceed.

### Real-life analogy

* Thread A holds **Resource 1** and waits for **Resource 2**
* Thread B holds **Resource 2** and waits for **Resource 1**

➡️ Both are stuck forever.

### Example

```java
class DeadlockExample {
    static final Object lock1 = new Object();
    static final Object lock2 = new Object();

    public static void main(String[] args) {
        Thread t1 = new Thread(() -> {
            synchronized (lock1) {
                synchronized (lock2) {
                    System.out.println("Thread 1");
                }
            }
        });

        Thread t2 = new Thread(() -> {
            synchronized (lock2) {
                synchronized (lock1) {
                    System.out.println("Thread 2");
                }
            }
        });

        t1.start();
        t2.start();
    }
}
```

### Conditions for Deadlock

1. Mutual Exclusion
2. Hold and Wait
3. No Preemption
4. Circular Wait

---

## 14. Why is thread output not ordered?

Thread execution order is **not guaranteed** because:

* JVM uses a **Thread Scheduler**
* Scheduler behavior is **JVM vendor & OS dependent**
* Multiple threads run **concurrently**

### Key Reason

Thread scheduling is handled internally by JVM and OS, not by the programmer.

### Important Note

* Even if output looks ordered once, it may change next time
* Synchronization can control execution order

---

## 15. What is a Daemon Thread in Java?

A **Daemon Thread** is a low-priority background thread that performs tasks like:

* Garbage Collection
* Memory cleanup
* Background monitoring

### Properties of Daemon Thread

* Runs in background
* JVM does **not wait** for daemon threads to finish
* JVM exits when all **user threads** finish
* Very low priority

### Example

```java
class DaemonExample extends Thread {
    public void run() {
        System.out.println("Daemon thread running");
    }

    public static void main(String[] args) {
        DaemonExample t = new DaemonExample();
        t.setDaemon(true);
        t.start();
    }
}
```

---

## 16. How to make a user thread a daemon thread?

We use the `setDaemon(true)` method.

### Rules

* Must be called **before** `start()`
* Calling it after `start()` throws `IllegalThreadStateException`

### Methods

```java
setDaemon(true);   // make daemon
isDaemon();        // check daemon
```

### Example

```java
Thread t = new Thread();
t.setDaemon(true);
t.start();
```

---

## 17. What are the tasks of the `start()` method?

The `start()` method performs **two main tasks**:

1. Registers the thread with **Thread Scheduler**
2. Internally calls the `run()` method

### Important

* A **new thread** is created
* Execution happens **concurrently**

---

## 18. Difference between `start()` and `run()` method

| start()                 | run()                       |
| ----------------------- | --------------------------- |
| Creates a new thread    | No new thread               |
| Calls run() internally  | Executes like normal method |
| Multithreading achieved | No multithreading           |

### Example

```java
t.start(); // creates new thread
t.run();   // runs in main thread
```

---

## 19. Can we overload the `run()` method?

✅ Yes, we can overload `run()`
❌ But it is **bad practice**

### Reason

* `start()` always calls **no-argument run()**
* Overloaded run() is never called automatically

### Conclusion

* Always **override** `run()`
* Do not overload it

---

## 20. Can we override the `start()` method?

❌ Technically possible
❌ Practically useless and dangerous

### Why?

* JVM internal thread setup does not happen
* No new thread is created
* `run()` may not execute properly

> Overriding `start()` breaks thread lifecycle and should never be done.

---

# Concurrency & Synchronization in Java

---

## 1. What is Concurrency in Java?

**Concurrency** means multiple threads making progress at the same time by sharing CPU and system resources.

* Threads may **run simultaneously** (multi-core CPU)
* Or **appear to run simultaneously** (context switching)

### Why concurrency is needed?

* Better CPU utilization
* Faster execution
* Responsive applications (UI, servers)

### Example

* Web server handling multiple user requests
* Banking system processing transactions

---

## 2. What is a Race Condition?

### Definition

A **race condition** occurs when **multiple threads access shared data at the same time**, and the final result depends on the **execution order of threads**.

### Key Point

**Race condition = Data inconsistency**

---

### Example (Race Condition)

```java
class Counter {
    int count = 0;

    void increment() {
        count++;
    }
}

public class RaceConditionDemo {
    public static void main(String[] args) throws InterruptedException {
        Counter c = new Counter();

        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 1000; i++) c.increment();
        });

        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 1000; i++) c.increment();
        });

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println(c.count);
    }
}
```

### Expected Output

```
2000
```

### Actual Output (Random)

```
1894
1972
1991
```

### Why this happens?

`count++` is **not atomic**
It involves:

1. Read value
2. Increment
3. Write back

Threads interfere with each other.

---

## 3. What is the `synchronized` keyword?

### Definition

`synchronized` ensures that **only one thread can access a critical section at a time**.

### Purpose

* Prevent race condition
* Ensure **thread safety**
* Maintain **data consistency**

---

### Synchronized Method Example

```java
class Counter {
    int count = 0;

    synchronized void increment() {
        count++;
    }
}
```

### What happens internally?

* Thread acquires **monitor lock**
* Other threads wait
* Lock is released after execution

---

### Synchronized Block Example

```java
void increment() {
    synchronized(this) {
        count++;
    }
}
```

### Why synchronized block is better?

* Smaller locked area
* Better performance
* More control

---

### Types of Synchronization

| Type            | Lock On         |
| --------------- | --------------- |
| Instance method | Current object  |
| Static method   | Class object    |
| Block           | Specific object |

---

### Interview Tip

> Synchronization solves race condition but may reduce performance.

---

## 4. What is Deadlock?

### Definition

**Deadlock** is a situation where **two or more threads are waiting forever** for each other’s resources.

### Real-Life Example

* Person A has pen, needs paper
* Person B has paper, needs pen
* Both wait forever

---

### Deadlock Code Example

```java
class DeadlockDemo {
    static final Object lock1 = new Object();
    static final Object lock2 = new Object();

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {
            synchronized (lock1) {
                try { Thread.sleep(100); } catch (Exception e) {}
                synchronized (lock2) {
                    System.out.println("Thread 1");
                }
            }
        });

        Thread t2 = new Thread(() -> {
            synchronized (lock2) {
                try { Thread.sleep(100); } catch (Exception e) {}
                synchronized (lock1) {
                    System.out.println("Thread 2");
                }
            }
        });

        t1.start();
        t2.start();
    }
}
```

---

### Four Necessary Conditions for Deadlock

1. **Mutual Exclusion** – Resource cannot be shared
2. **Hold and Wait** – Thread holds one resource and waits
3. **No Preemption** – Resource cannot be forcibly taken
4. **Circular Wait** – Circular dependency

If any one condition is broken → deadlock avoided

---

### How to Prevent Deadlock?

* Lock resources in **same order**
* Use **tryLock()**
* Avoid nested locks
* Minimize synchronized blocks

---

## 5. What is the `volatile` keyword?

### Definition

`volatile` ensures **visibility of changes** to variables across threads.

### Problem it solves

* **Visibility issue**
* Not atomicity

---

### Example Without volatile

```java
class Test {
    boolean running = true;

    void run() {
        while (running) {
        }
    }

    void stop() {
        running = false;
    }
}
```

Thread may **never stop** due to cached value.

---

### Example With volatile

```java
class Test {
    volatile boolean running = true;
}
```

Now all threads see the latest value.

---

### Important Points About volatile

| Feature     | volatile                 |
| ----------- | ------------------------ |
| Visibility  | ✅ Yes                    |
| Atomicity   | ❌ No                     |
| Locking     | ❌ No                     |
| Performance | Better than synchronized |

---

### volatile vs synchronized

| Feature    | volatile     | synchronized      |
| ---------- | ------------ | ----------------- |
| Visibility | Yes          | Yes               |
| Atomicity  | No           | Yes               |
| Blocking   | No           | Yes               |
| Use case   | Status flags | Critical sections |

---

## 6. Race Condition vs Deadlock (Interview Favorite)

| Race Condition            | Deadlock                   |
| ------------------------- | -------------------------- |
| Incorrect output          | Program stuck              |
| Caused by data access     | Caused by resource waiting |
| Solved by synchronization | Solved by lock ordering    |

---

* **Race condition**: Multiple threads modifying shared data unpredictably
* **synchronized**: Mutual exclusion mechanism in Java
* **Deadlock**: Circular waiting of threads for resources
* **volatile**: Guarantees visibility, not atomicity

---

> How do you ensure thread safety?


> “By using synchronization, atomic variables, volatile keyword, and high-level concurrency utilities depending on use case.”

---
# Multithreading & Concurrency: Trap Questions for Interviews


## 1. Thread Creation: `start()` vs `run()`

**Q:** What happens if you call `run()` instead of `start()` on a thread?

**Trap:** Many say "a new thread is created" (wrong).

**Answer:**

* `run()` executes in the **current thread** like a normal method.
* `start()` **creates a new thread** and executes `run()` asynchronously.

**Example:**

```java
Thread t = new Thread(() -> System.out.println(Thread.currentThread().getName()));
t.run();   // prints main
t.start(); // prints Thread-0
```

---

## 2. Thread Priority

**Q:** If you set thread priority to MAX, will it always run first?

**Trap:** Some think priority guarantees execution order.

**Answer:**

* Thread priority is just a **hint to the OS scheduler**.
* Execution order is **not guaranteed**.

---

## 3. Deadlock

**Q:** Can deadlock occur even if we use `synchronized` correctly?

**Trap:** Many say “No”.

**Answer:**

* Yes, deadlock can occur if **threads hold locks in circular order**.
* Example:

```java
synchronized(lock1) {
    synchronized(lock2) {
        // work
    }
}
```

* If two threads swap locks, deadlock may occur.

---

## 4. Volatile Keyword

**Q:** Does `volatile` make operations atomic?

**Trap:** Many incorrectly say “Yes”.

**Answer:**

* `volatile` **guarantees visibility** of variable changes across threads.
* It **does NOT guarantee atomicity** (e.g., `x++` is not atomic).

---

## 5. Overriding `start()` Method

**Q:** Can we override `start()` in Thread class?

**Trap:** Some say it’s safe to do.

**Answer:**

* You **can override**, but JVM thread initialization may break.
* Always call `super.start()` to create a new thread properly.

---

## 6. Daemon vs User Threads

**Q:** JVM waits for all threads before exiting. True or False?

**Trap:** Many say **true**.

**Answer:**

* JVM **waits only for user threads**, not daemon threads.
* Example:

```java
Thread t = new Thread(() -> System.out.println("Daemon running"));
t.setDaemon(true);
t.start();
System.out.println("Main thread exiting");
```

* Daemon thread may not finish if main exits early.

---

## 7. Synchronized Keyword

**Q:** Does `synchronized(this)` lock all objects?

**Trap:** Many say yes.

**Answer:**

* `synchronized(this)` locks **only the current object**.
* To synchronize across objects, **use a shared lock**.

---

## 8. Executor & Thread Pools

**Q:** Does `submit()` block until task completes?

**Answer:**

* No, `submit()` returns a **Future immediately**.
* Call `future.get()` to block until task completes.

**Trap Points:**

* Forgetting `shutdown()` → memory leaks
* Overloading thread pool → tasks may never run

---

## 9. Race Condition

**Q:** Does `AtomicInteger` eliminate all race conditions?

**Trap:** Some say yes.

**Answer:**

* Atomic operations are safe **only for that variable**.
* Race conditions can still occur when multiple shared resources are involved.

---

## 10. `wait()` vs `sleep()`

**Q:** Does `Thread.sleep()` release the lock?

**Trap:** Many say yes.

**Answer:**

* **False.** `sleep()` does **not release locks**.
* `wait()` releases the lock on the monitor.

---

## 11. Thread Scheduling & Output Order

**Q:** Why is thread output not ordered?

**Answer:**

* Thread execution depends on **ThreadScheduler** and OS scheduling.
* **JVM and OS control scheduling**, so order is unpredictable.
* Using `synchronized` can enforce order.

---

## 12. Key JVM Concepts

**Q:** Can `volatile` guarantee execution order?

**Answer:**

* `volatile` **guarantees visibility**, but **does not prevent instruction reordering**.
* To guarantee order, use `synchronized` or **locks**.

---



#Advanced  Topics

##Happens-Before relationship

##Memory visibility vs atomicity

##False sharing

##Instruction reordering

##Java Memory Model (JMM)

##ReentrantLock vs synchronized

##CAS (Compare-And-Swap)




