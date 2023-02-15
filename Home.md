This repository demonstrates different ways of locking resources in Java.

- [[Intrinsic locks]] are easy to use because they are built into the language with the `synchronized` keyword.
- Explicit locks are more flexible (and more error prone) than intrinsic locks because they support unstructured locking and unlocking.
  - [[Reentrant locks]] support fairness, polling, timeouts, and interruptible waits.
  - [[Read-write locks]] support multiple readers at the same time.
  - [[Stamped locks]] support optimistic reads and conditional writes.

The mentioned features are documented here using examples that demonstrate how and when to use them.
