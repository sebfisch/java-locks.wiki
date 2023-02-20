[Intrinsic locks](https://docs.oracle.com/javase/tutorial/essential/concurrency/locksync.html)
are the standard mechanism to synchronize access to shared resources in Java.
Programmers can use the `synchronized` keyword to limit the number of threads that are able to execute a block of code concurrently.

## Synchronized `Account` methods

The [IntrinsicBank](https://github.com/sebfisch/java-locks/blob/latest/src/main/java/sebfisch/accounts/IntrinsicBank.java) class implements banks with accounts that are synchronized using intrinsic locks.

When creating an account,
it is registered in the list of all created accounts using the base class.

```java
  @Override
  public Account createAccount() {
    return registeredAccount(new Account());
  }
```

The nested `Account` class stores the account balance which is initialized as zero.

```java
  static class Account implements Bank.Account {
    private int balance;
    public Account() {
      balance = 0;
    }
    // more definitions follow
  }
```

The `balance` method uses the `synchronized` keyword ensuring that only one thread at a time can execute its body.

```java
    @Override
    synchronized public int balance() {
      return balance;
    }
```

As a result, callers of this method will block,
if another thread is executing any block of code
that is synchronized on the same `Account` instance.

The next method also uses the `synchronized` keyword and adds money to the account.

```java
    @Override
    synchronized public void deposit(int amount) {
      assert amount >= 0;
      balance += amount;
    }
```

The method `withdraw` is also locked using the `synchronized` keyword.

```java
    @Override
    synchronized public void withdraw(int amount) throws InsufficientFundsException {
      assert amount >= 0;
      if (balance < amount) throw new InsufficientFundsException();
      balance -= amount;
    }
```

In addition to manipulating the internal `balance` value,
it checks whether enough money is available and throws an exception if not.

## Synchronized `transfer` method

Overriding the `transfer` method is not quite as simple because it involves two accounts.

### Deficient attempts of synchronization

As an insufficient first try, we might override `transfer` using the `synchronized` keyword
just like we did with the `Account` methods.

```java
  @Override
  synchronized public void transfer(Account from, Account to, int amount) throws InsufficientFundsException {
    super.transfer(from, to, amount);
  }
```

With this implementation (using the default implementaiton of `transfer`) we would
successfully prevent multiple `transfer` calls on the same `IntrinsicBank` instance.
However, if other threads have access to the same `Account` instances,
race conditions would still be possible.
To prevent them, we need to synchronize `transfer` on both involved accounts,
not on the bank.
As an additional benefit, transfers between independent accounts can be executed in parallel.

The `synchronized` keyword can be used with an argument
to block access to arbitrary blocks of code using the intrinsic lock of the passed object.
So, as a still deficient second try,
we can guard the call to the default implementation using two `synchronized` statements.

```java
  @Override
  public void transfer(Account from, Account to, int amount) throws InsufficientFundsException {
    synchronized (from) {
      synchronized (to) {
        super.transfer(from, to, amount);
      }
    }
  }
```

This implementation successfully prevents race conditions when accessing accounts,
but it has a different problem.
A thread might successfully aquire the intrinsic lock for the first account
but block when trying to aquire the second account.
In this case it would hold the lock for the first account as long as it is waiting for the second.
If the thread holding the lock for the second account is itself waiting for the lock on the first account, both threads would wait for each other in a [deadlock](https://en.wikipedia.org/wiki/Deadlock).
The described situation is possible, for example,
if two threads execute bank transfers in opposite directions.

### Deadlock prevention

A common strategy to prevent deadlocks is to always take multiple locks in a fixed order.
We can implement this strategy by ordering accounts by their position in the list of registered accounts.

```java
  @Override
  public void transfer(Account from, Account to, int amount) throws InsufficientFundsException {
    if (accounts.indexOf(from) <= accounts.indexOf(to)) {
      synchronized (from) {
        synchronized (to) {
          super.transfer(from, to, amount);
        }
      }
    } else {
      synchronized (to) {
        synchronized (from) {
          super.transfer(from, to, amount);
        }
      }
    }
  }
```

Although it is also a shared resource, we do not additionally synchronize access to the `accounts` list, because registered accounts never change their position, once added to the list.
