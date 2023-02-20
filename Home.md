This repository demonstrates different ways of locking resources in Java.

- [[Intrinsic locks]] are easy to use because they are built into the language with the `synchronized` keyword.
- Explicit locks are more flexible (and error prone) than intrinsic locks because they support unstructured locking and unlocking.
  - [[Reentrant locks]] support fairness as well as polled, timed, and interruptible lock aquisition.
  - [[Read-write locks]] support multiple readers at the same time.
  - [[Stamped locks]] support optimistic reads (without blocking).

The mentioned features are documented here using examples that demonstrate how and when to use them.

As an example for a shared resource we will implement bank accounts and synchronize access to them in different ways.
Here is their interface:

https://github.com/sebfisch/java-locks/blob/cb0d031e988b5a0b93cd8802febd824b47aeb8da/src/main/java/sebfisch/accounts/Bank.java#L7-L15
