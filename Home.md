This repository demonstrates different ways of locking resources in Java.

## Locking mechanisms

- [[Intrinsic locks]] are easy to use because they are built into the language with the `synchronized` keyword.
- Explicit locks are more flexible (and error prone) than intrinsic locks because they support unstructured locking and unlocking.
  - [[Reentrant locks]] support fairness as well as polled, timed, and interruptible lock aquisition.
  - [[Read-write locks]] support multiple readers at the same time.
  - [[Stamped locks]] support optimistic reads (without blocking).

The mentioned features are documented here using examples that demonstrate how and when to use them.
The test programs require Java version 17 or later and no other dependencies.

## Code examples

As an example for a shared resource, we will implement bank accounts and synchronize access to them in different ways.

```java
  interface Account {
    int balance();
    void deposit(int amount);
    void withdraw(int amount) throws InsufficientFundsException;
  }
```

The interface for bank accounts is wrapped in an interface for banks which provide a method `createAccount` to create new accounts.
[`InsufficientFundsException`](https://github.com/sebfisch/java-locks/blob/latest/src/main/java/sebfisch/accounts/InsufficientFundsException.java) is an empty subclass of `Exception`
used to signal that the current `balance` does not allow to `withdraw` the specified `amount`.

Synchronization is required when transferring money from one account to another.
Otherwise, multiple threads might read the current balance of the same account
before they transfer money to another account and then update this balance.
As a result, only the last update would take effect,
a [race condition](https://en.wikipedia.org/wiki/Race_condition).

The interface [`Bank<A extends Bank.Account>`](https://github.com/sebfisch/java-locks/blob/latest/src/main/java/sebfisch/accounts/Bank.java) contains a default implementation of the `transfer` method that is not synchronized.

```java
  default void transfer(A from, A to, int amount) throws InsufficientFundsException {
    from.withdraw(amount);
    to.deposit(amount);
  }
```

If the withdrawal fails due to insufficient funds in the source account,
no money is deposited in the target account.

Apart from implementing locked versions of all `Account` methods,
we will also override the `transfer` method of the `Bank` interface with a locked version.

## Performance tests

To get an impression[^jmh] of performance differences between the different implementations,
there is a [test program](https://github.com/sebfisch/java-locks/blob/latest/src/main/java/sebfisch/accounts/Simulation.java) simulating different scenarios of accessing bank accounts.

[^jmh]: More serious performance tests should be performed with the [Java Microbenchmark Harness (JMH)](https://github.com/openjdk/jmh).

The simulation uses an [`ExecutorService`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ExecutorService.html) to execute transfers and balance checks between different accounts with a pool of 16 threads.[^pools]
The read operations use a lock-free [`LongAdder`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html) to accumulate balances.
Atomic classes like `LongAdder` are out of scope for this overview but an interesting alternative to locked resources for thread-safe programming.

[^pools]: We use `Executors.newFixedThreadPool` because `Executors.newCachedThreadPool` was several orders of magniture slower in our simulation.

The simulation is executed for all bank implementations using five different scenarios.
In all scenarios a random selection of 10 created bank accounts is accessed concurrently.
The total number of submitted tasks is 10 million.
The read-only and write-only scenarios perform only balance checks and only transfers, respectively.
There are two more scenarios performing either balance checks or transfers predominantly
with a ratio of 100 to 1.
A fifth scenario performs the same number of balance checks and transfers.

The following figure shows median run times in milliseconds
out of five runs for each combination of bank implementation and scenario.

![Performance figures](https://github.com/sebfisch/java-locks/raw/latest/performance.png)

We can see that in scenarios with predominant writes intrinsic locks perform better than all explicit lock implementations in our experiment.
Moreover, the advantage of stamped and read-write locks in predominant read scenarios does not appear to be significant.
The performance of intrinsic locks appears to be roughly the same as explicit locks when there are many reads and better when there are predominantly writes.

## Tasks

These tasks are designed to explore the interface of explicit locks and check their performance on different systems.

### Performance test

Run the [`Simulation`](https://github.com/sebfisch/java-locks/blob/latest/src/main/java/sebfisch/accounts/Simulation.java) on your own machine and compare your results.
Adjust the `NUMBER_OF_THREADS` and observe performance differences.
Experiment with different ratios of read and write tasks and note your findings.

### Timed lock aquisition

Refactor the `transfer` methods of the bank implementations with explicit locks to use timed lock aquisition.
Use `tryLock` with a small random timeout to avoid spinning when locks are held by other threads.

### The light switch problem

Simulate a variant of the [Light Switch Problem](https://www.youtube.com/watch?v=-UBDRX6bk-A)
where all people flip light switches concurrently.
Implement it using a suitable falvor of explicit locks and then compare it with [my implementation](https://github.com/sebfisch/java-locks/blob/latest/src/main/java/sebfisch/lights/LightSwitches.java) using intrinsic locks.

## Discussion

### Alternative bank interface

Instead of on banks,
we could also implement a `transfer` method (with a soingle argument) on accounts.
How would such a change affect the implementation with respect to deadlock prevention?

### Extra flexibility of explicit locks

Discuss different scenarios from you own experience
where the extra flexibility of explicit locks is useful.
