# Thread HW1

## Overview

Write a program demonstrating POSIX thread creation, scheduling, and non-deterministic execution order.

---

## `hellomany.c`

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
  
