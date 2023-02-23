The [`StampedLock`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/locks/StampedLock.html) class also provides separate locks for read and write access.
But unlike the other lock implementations, stamped locks are not reentrant.
Repeated write lock aquisitions by the same thread block and the methods for lock aquisition return a so called stamp that must be used for lock release.

A more important use of the stamps is for so called optimistic read access.
Stamped locks provide a method `tryOptimisticRead` that does not aquire the read lock
but still returns a stamp.
The stamp can later be passed to the method `validate` to check if the write lock has been aquired
in the meantime.
If `validate` returns `true` optimistic read access can be completed without aquiring a lock.
Otherwise the data accessed in the meantime must be considered invalid and accessed again.

Stamped locks provide methods returning views of the read and write locks
that can be used without stamps.
Unlike normal read-write locks, they also provide methods for up- and downgrading stamps.

With stamped locks optimistic readers do not block writers but writers can invalidate the data read by optimistic readers.
This mechanism can be a performance improvement over other read-write locks
when optimistic readers often succeed without aquiring a lock.

## Guarded `Account` methods

Our last implementation of bank accounts holds a stamped lock.

```java
  public static class Account implements Bank.Account {
    StampedLock lock = new StampedLock();
    private int balance = 0;
    // method definitions omitted
  }
```

### Explicit lock release with stamps

The method `withdraw` is similar to the previous implementations using explicit locks
but uses stamps for lock release.

```java
    @Override
    public void withdraw(int amount) throws InsufficientFundsException {
      assert amount >= 0;
      long stamp = lock.writeLock();
      try {
        if (balance < amount) {
          throw new InsufficientFundsException();
        }
        balance -= amount;
      } finally {
        lock.unlockWrite(stamp);
      }
    }
```

The method `deposit` can be implemented similarly.

### Optimistic read access

The method `balance` tries to read the current balance optimistically.

```java
    @Override
    public int balance() {
      long stamp = lock.tryOptimisticRead();
      final int result = balance;

      if (lock.validate(stamp)) {
        return result;
      }

      stamp = lock.readLock();
      try {
        return balance;
      } finally {
        lock.unlockRead(stamp);
      }
    }
```

If the accessed `balance` is invalidated by a writer,
the implementation discards the stored `result`
and aquires a read lock (possibly after waiting for it to become available)
before reading the `balance` again.

## Guarded `transfer` method

The implementation of `transfer` is complicated due to stamped locks not being reentrant.
On one hand, we need a special case for transfers of an account to itself
to avoid trying to take the same lock twice.
On the other hand, we cannot reuse the default implementation of `transfer` in our implementation
because it would call `withdraw` and `deposit`
trying to aquire write locks while already holding them.

Our implementation uses lock polling to avoid deadlocks.

```java
  @Override
  public void transfer(Account from, Account to, int amount) throws InsufficientFundsException {
    assert amount >= 0;

    if (from == to) {
      return; // or we would try to take the same lock twice
    }

    long fromStamp;
    long toStamp;
    while (true) {
      if ((fromStamp = from.lock.tryWriteLock()) != 0L) {
        try {
          if ((toStamp = to.lock.tryWriteLock()) != 0L) {
            try {
              if (from.balance < amount) {
                throw new InsufficientFundsException();
              }
              from.balance -= amount;
              to.balance += amount;
              return;
            } finally {
              to.lock.unlockWrite(toStamp);
            }
          }
        } finally {
          from.lock.unlockWrite(fromStamp);
        }
      }
    }
  }
```

The method `tryWriteLock` returns the number `0L` instead of a stamp if another thread is already holding the lock.
Like in the other explicit lock implementations,
there are additional methods supporting interruptible lock aquisition and timeouts.

## Thread coordination

Stamped locks do not support conditions for thread coordination.
The method `newCondition` on views of the read and write locks
throw an `UnsupportedOprationException`.

## Summary

Stamped locks are read-write locks that support optimistic reads
which can be beneficial compared to other read-write locks.
Unlike the other lock implementations, stamped locks are not reentrant
and do not support thread coordination,
which can make them more difficult to use.
