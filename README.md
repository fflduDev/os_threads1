# Thread HW1

## Overview

Two programs demonstrating POSIX thread creation, scheduling, and non-deterministic execution order.

---

## Part A — `hellomany.c`

Write a program that creates **N threads** (specified on the command line), each of which prints a hello message and its own thread ID.

To observe how thread execution interleaves, make the **main thread sleep for 1 second for every 5 threads it creates**.

### Compile & Run

```bash
gcc -pthread -o hellomany hellomany.c
./hellomany 8
```

### Sample Output

```
I am thread 72347328. Created new thread (70250912) in iteration 0...
Hello from thread 70250912 - I was created in iteration 0!
I am thread 72347328. Created new thread (61534624) in iteration 1...
I am thread 72347328. Created new thread (53080480) in iteration 2...
I am thread 72347328. Created new thread (44626336) in iteration 3...
I am thread 72347328. Created new thread (36172192) in iteration 4...
I am thread 72347328. Created new thread (27718048) in iteration 5...
Hello from thread 61534624 - I was created in iteration 1!
Hello from thread 53080480 - I was created in iteration 2!
Hello from thread 44626336 - I was created in iteration 3!
Hello from thread 36172192 - I was created in iteration 4!
Hello from thread 27718048 - I was created in iteration 5!
I am thread 72347328. Created new thread (19263904) in iteration 6...
I am thread 72347328. Created new thread (10809760) in iteration 7...
Hello from thread 19263904 - I was created in iteration 6!
Hello from thread 10809760 - I was created in iteration 7!
```

### What to observe

- The main thread ID stays constant throughout.
- Threads 1–5 print their hellos in a burst during the `sleep(1)` — the scheduler hands them CPU time while main is sleeping.
- Thread execution order is controlled by the OS scheduler, not creation order.

---

## Part B — `hellomany2.c`

Extend the program to demonstrate that **thread completion order is non-deterministic**. Each thread is assigned a random sleep time (1–3 seconds) and prints when it wakes up.

Creation order and completion order will not match.

### Compile & Run

```bash
gcc -pthread -o hellomany2 hellomany2.c
./hellomany2 6
```

### Sample Output

```
Created thread #0 (will sleep 2 second(s))
Created thread #1 (will sleep 3 second(s))
Created thread #2 (will sleep 1 second(s))
Created thread #3 (will sleep 3 second(s))
Created thread #4 (will sleep 2 second(s))
Created thread #5 (will sleep 1 second(s))
Thread #2 waking up - I slept 1 second(s)
Thread #5 waking up - I slept 1 second(s)
Thread #0 waking up - I slept 2 second(s)
Thread #4 waking up - I slept 2 second(s)
Thread #1 waking up - I slept 3 second(s)
Thread #3 waking up - I slept 3 second(s)
```

### What to observe

- Threads finish in sleep-time order, not creation order.
- Two threads with the same sleep time may finish in either order — the scheduler decides.
- This is why you **cannot rely on thread scheduling order** — synchronization primitives (mutexes, condition variables) exist precisely for this reason.

---

## Key Concepts

- `pthread_create()` — spawns a new thread
- `pthread_exit()` — terminates a thread (calling it in `main` lets spawned threads finish)
- `pthread_self()` — returns the calling thread's ID
- `sleep()` — yields CPU, allowing other threads to run
- Thread IDs are assigned by the OS and are not sequential

## Compilation Note

Always link with `-pthread`:

```bash
gcc -pthread -o <output> <source>.c
```
