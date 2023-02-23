The [`ReentrantReadWriteLock`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/locks/ReentrantReadWriteLock.html) class is another reentrant implementation of explicit locks.

Unlike `ReentrantLock` it provides two coordinated locks that can be aquired separately for reading and writing.
As long as no thread has aquired the write lock, multiple threads can aquire the read lock simultaneously.
The write lock can only be obtained when no other thread holds a read or write lock.
As a consequence, multiple threads reading a shared resource do not block each other
which can be beneficial when the resource is read often and written to rarely.

A thread holding the write lock can _downgrade_ it by aquiring a read lock and then releasing the write lock.
However, upgrading a read lock (by aquiring a write lock when hildung a read lock) is not supported.

Read-write locks are used in a similar way to explicit reentrant locks.
They also support a fairness policy to serve threads in approximate arrival order with a twist:
a fair read lock cannot be obtained if another thread is waiting for the write lock
even if the write lock is not currently held due to other threads holding a read lock.

## Guarded `Account` methods

The next implementation of bank accounts holds an unfair read-write lock.

```java
  static class Account implements Bank.Account {
    ReentrantReadWriteLock lock = new ReentrantReadWriteLock();
    private int balance = 0;
    // method definitions omitted
  }
```

The `balance` and `deposit` methods aquire read and write locks, respectively.

```java
    @Override
    public int balance() {
      lock.readLock().lock();
      try {
        return balance;
      } finally {
        lock.readLock().unlock();
      }
    }

    @Override
    public void deposit(int amount) {
      assert amount >= 0;
      lock.writeLock().lock();
      try {
        balance += amount;
      } finally {
        lock.writeLock().unlock();
      }
    }
```

The method `withdraw` can also be implemented using the write lock as explicit lock.

## Guarded `transfer` method

We can implement the `transfer` method with lock polling again.

```java
  @Override
  public void transfer(Account from, Account to, int amount) throws InsufficientFundsException {
    while (true) {
      if (from.lock.writeLock().tryLock()) {
        try {
          if (to.lock.writeLock().tryLock()) {
            try {
              Bank.super.transfer(from, to, amount);
              return;
            } finally {
              to.lock.writeLock().unlock();
            }
          }
        } finally {
          from.lock.writeLock().unlock();
        }
      }
    }
  }
```

The read and write locks implement the same [`Lock`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/locks/Lock.html) interface implemented by explicit reentrant locks.
As a consequence, they too support interruptible lock aquisition and timeouts.

## Thread coordination

`ReentrantReadWriteLock` supports conditions for thread coordination on write locks but not on read locks, where they would be of little use.

## Summary

`ReentrantReadWriteLock` provides two coordinated locks to separate read from write access.
They are similar to `ReentrantLock` but can be more efficient when resources are predominantly accessed for reading.
