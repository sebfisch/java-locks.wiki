This repository demonstrates different ways of locking resources in Java.

- [[Intrinsic locks]] are easy to use because they are built into the language with the `synchronized` keyword.
- Explicit locks are more flexible (and error prone) than intrinsic locks because they support unstructured locking and unlocking.
  - [[Reentrant locks]] support fairness as well as polled, timed, and interruptible lock aquisition.
  - [[Read-write locks]] support multiple readers at the same time.
  - [[Stamped locks]] support optimistic reads (without blocking).

The mentioned features are documented here using examples that demonstrate how and when to use them.

## Bank accounts

As an example for a shared resource, we will implement bank accounts and synchronize access to them in different ways.

```java
  interface Account {
    int balance();
    void deposit(int amount);
    void withdraw(int amount) throws InsufficientFundsException;
  }
```

The interface for bank accounts is wrapped in an interface for banks which provide a method `createAccount` to create new accounts.
[]`InsufficientFundsException`](https://github.com/sebfisch/java-locks/blob/latest/src/main/java/sebfisch/accounts/InsufficientFundsException.java) is an empty subclass of `Exception`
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
We use the following [abstract base class](https://github.com/sebfisch/java-locks/blob/latest/src/main/java/sebfisch/accounts/AbstractBank.java) for our bank implementations,
which stores a list of all created accounts.

```java
public abstract class AbstractBank<A extends Bank.Account> implements Bank<A> {
  protected final List<A> accounts = new ArrayList<>();
  protected A registeredAccount(A account) {
    accounts.add(account);
    return account;
  }
}
```
