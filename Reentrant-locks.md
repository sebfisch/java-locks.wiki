The [`ReentrantLock`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html) class implements locks with a behaviour similar to intrinsic locks but with more flexibility in lock aquisition and release.

Instances of `ReentrantLock` do not require a block structure to be aquired (at the beginning of the block) and relased (at the end of the block) like intrinsic locks.
While a block structure is often natural, it would be possible to aquire an explicit lock in one method and release it in another.
The added flexibility is paired with added responsibility,
because explicit locks are not released automatically
but need to be released explicitly.
Failing to release a lock,
for example in the presence of exceptions,
could result in unintended deadlocks.

## Guarded `Account` methods

We demonstrate the use of explicit locks with an alternative implementation [`ReentrantBank`](https://github.com/sebfisch/java-locks/blob/latest/src/main/java/sebfisch/accounts/ReentrantBank.java) of the `Bank` interface.
The nested `Account` class holds an explicit lock.

```java
  static class Account implements Bank.Account {
    ReentrantLock lock = new ReentrantLock();
    private int balance = 0;
    // method definitions omitted
  }
```

The is an alternative constructor that accepts a `boolean` as argument,
specifying a fairness policy.
When passing `true`, locks favor granting access to to the longest waiting thread,
while otherwise there is no particular access order.
Fairness does come at a cost but can be used
when lock aquisition times vary too much.

### Ensuring lock release

It is idiomatic to wrap guarded code with `try/finally` directly after aquiring an explicit lock
to ensure that the lock will be relased.
The `withdraw` method uses this idiom.

```java
    @Override
    public void withdraw(int amount) throws InsufficientFundsException {
      assert amount >= 0;

      lock.lock();
      try {
        if (balance < amount) {
          throw new InsufficientFundsException();
        }

        balance -= amount;
      } finally {
        lock.unlock();
      }
    }
```

The methods `balance` and `deposit` can be adjusted similarly.

### Interruptible lock aquisition

As an alternative to the `lock` method,
`ReentrantLock` provides a method `lockInterruptibly`
that throws an `InterruptedException` when the thread is interrupted
while waiting to aquire a lock.
This mechanism could be used to react to detected deadlocks.

## Guarded `transfer` method

With intrinsic locks, we used lock ordering to prevent deadlocks caused by `transfer`.
This time we will use a different strategy.

### Lock polling

The `ReentrantLock` class provides a method `tryLock`
that aquires a lock only if it is not currently held by another thread
and returns a `boolean` indicating whether the lock has been aquired or not.
When using this method to implement `transfer`
we do not need to aquire different locks in a specific order.
However, using the `try/finally` idiom to release the locks
still leads to a deeply nested block structure.

```java
  @Override
  public void transfer(Account from, Account to, int amount) throws InsufficientFundsException {
    while (true) {
      if (from.lock.tryLock()) {
        try {
          if (to.lock.tryLock()) {
            try {
              Bank.super.transfer(from, to, amount);
              return;
            } finally {
              to.lock.unlock();
            }
          }
        } finally {
          from.lock.unlock();
        }
      }
    }
  }
```

This implementation calls `Bank.super.transfer` when both locks have been aquired.
For this to work, it is, again, important that the lock implementation is _reentrant_
because the default implementation calls `withdraw` and `deposit` which aquire the locks again.

When one of the locks is held by another thread,
the implementation loops (potentially indefinitely) until both locks can be aquired.
To prevent [spinning](https://en.wikipedia.org/wiki/Busy_waiting) `tryLock` can be called with additional arguments specifying a timeout.
When specifying a timeout,
`tryLock` does not return immediately if another thread is holding the lock
but waits until the lock is released or the timeout expires.
Like `lockInterruptibly`, `tryLock` with a timeout throws an `InterruptedException`
if the thread is interrupted while waiting to aquire the lock.

### Task: timed lock aquisition

Refactor `transfer` to use `tryLock` with a small random timeout each time it is called.

## Thread coordination

Explicit locks support thread coordination via associated [`conditions`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/locks/Condition.html).
Conditions can be created with the `newCondition` method defined by `ReentrantLock`.
They provide methods `await`, `signal`, and `signalAll` corresponding to `wait`, `notify`, and `notifyAll` used with intrinsic locks.
There are more variants of `await` for preventing interruptions and using timeouts.

Unlike with intrinsic locks,
there can be more than one condition associated with an explicit lock.
In a producer/consumer scenario this is useful to wait for different reasons.
For example,
a consumer may wait for items to be produced
and a producer may wait for space to be available for new items.
If they call `await` on different conditions,
producers and consumers can be signaled independently
depending on which condition is satisfied.
As a consequence, we can signal only one waiting thread
that is guaranteed to be able to make progress
and prevent other threads from being woken up only to be suspended again immediately.

## Summary

`ReentrantLock` implements explicit locks with a behaviour similar to intrinsic locks.
At the cost of managing lock release explicitly we can
manage deadlocks with interruptible lock aquisition, lock polling and timeouts;
and coordinate threads with multiple conditions on a single lock.
