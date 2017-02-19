Async/Await Support in P#
=========================

The aim of this document is to discuss the design of `async`/`await` support in P#, as well as various implementation details. This feature is being prototyped in the `async-wip` branch.

##Aim
Provide support for `async`/`await` inside the P# runtime (so actions such as `Receive` become non-blocking), and expose `async` action handlers which the user can implement (to call user/library `async` methods or P# `async` methods such as `Receive`).

##API changes
###Async action handlers in P# machines
In the original P#, action handlers in a P# machine could only be declared as `void`:
```c#
void Foo() {
  this.Bar();
}
```
Now, action handlers can be _optionally_ declared as `async`:
```c#
async Task Foo() { ... }
```
P# async action handlers can only return a `Task` (neither `void` nor `Task<T>` is allowed). Return type `void` is not allowed because exceptions are not propagated to the caller (and its necessary for P# to be able to catch exceptions in user code!), whereas `Task<T>` is not allowed for the same reason that original action handlers can only be `void`.

The main purpose of the new async action handlers is to allow the user to invoke `async` methods and `await` on them to enable non-blocking asynchronous execution:
```c#
async Task Foo() {
  await this.Receive(typeof(SomeEvent));
}
```

###Non-blocking receive
The `Receive` method of a P# machine has become `async`, so the user can `await` on it without blocking:
```c#
async Task<Event> Receive(params Type[] eventTypes) {}
```
Internally, this is implemented by invoking `await` on a per-machine `TaskCompletionSource<Event>`. This completion source is set to complete whenever the machine receives an event of the waiting-to-receive type (or is synchronously set to completion if it already has such an event in the queue when `Receive` is invoked).