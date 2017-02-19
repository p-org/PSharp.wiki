Async/Await Support in P#
=========================

The aim of this document is to discuss the design of `async`/`await` support in P#, as well as various implementation details. This feature is being prototyped in the `async-wip` branch.

##Aim
Provide support for `async`/`await` inside the P# runtime (so actions such as `Receive` become non-blocking), and expose `async` action handlers which the user can implement (to call user/library `async` methods or P# `async` methods such as `Receive`).

##List of changes
This is the list of current changes (both internal and API-wise).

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

###Asynchronous access to the event queue
Various operations inside a P# machine require accessing the event queue, dequeuing an event and processing it. Because P# machine execute concurrently to each other, access to the event queue **must** be synchronised to avoid race conditions. In the original P#, this was implemented using a `lock` operation. To _avoid_ blocking, monitor-based locking has been replaced with a `SemaphoreSlim` (see [msdn](https://msdn.microsoft.com/en-us/library/system.threading.semaphoreslim(v=vs.110).aspx)), a lightweight semaphore that allows an `async` method to asynchronously wait on it by invoking `WaitAsync` (see [msdn](https://msdn.microsoft.com/en-us/library/hh462740(v=vs.110).aspx)).

###Other asynchronous APIs
Currently, the following P# machine APIs: `CreateMachine`, `Send`, `Monitor` and `Pop` have become `async`.

This is a bit counter-intuitive because (1) the user expectation for `CreateMachine` and `Send` is that they are already asynchronous (the P# runtime provides this) and (2) because `Monitor` and `Pop` must execute synchronously. I do not particularly like this design, but I exposed these methods as `async` because they are internally either awaiting a resource (e.g. the input queue) or awaiting another async method to complete (e.g. execute the `OnExit` action in the case of `Pop`). Using `async`/`await` in the code is like a virus, it propagates everywhere :-)

The rule is that the programmer **must** call these methods with `await` to comply with P# semantics. This could be easily checked with a lightweight static analysis.