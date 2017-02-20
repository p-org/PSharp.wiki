Async/Await Support in P#
=========================

The aim of this document is to discuss the design of `async`/`await` support in P#, as well as various implementation details. This feature is being prototyped in the `async-wip` branch.

##Aim
Provide support for `async`/`await` inside the P# runtime (so actions such as `Receive` become non-blocking), and expose `async` action handlers which the user can implement (to call user/library `async` methods or P# `async` methods such as `Receive`).

##API and runtime changes
This is the list of changes in the current prototype.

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
```c#
await this.InboxLock.WaitAsync();
try
{
  ...
}
finally
{
   this.InboxLock.Release();
}
```

###Fire and forget
Whenever a new machine is created using `CreateMachine` or an event is being send and no event handler is available (because the task naturally terminated due to an empty queue), a new asynchronous event handler is being spawned in a fire-and-forget fashion:
```c#
private void RunMachineEventHandler(Machine machine, Event e = null, bool isFresh = false)
{
  Task.Run(async () =>
  {
    try
    {
      if (isFresh)
      {
        await machine.GotoStartState(e);
      }

      await machine.RunEventHandler();
    }
    catch (Exception ex) { ... }
  });
}
```
We offload the event handler in a new TPL task so that the target machine can execute concurrently on the (default for now) threadpool. We do this in a fire-and-forget fashion, because we do not want to `await` on completion of this event handler from whichever P# machine caused this handler to spawn.

###Use of asynchronous collections
To avoid blocking, we introduced asynchronous wrappers of `List` and `Dictionary` which use `SemaphoreSlim` to synchronise access in a non-blocking fashion.

This might be an overkill for some cases, and we should consider using `System.Collections.Concurrent` when necessary. For example, the P# runtime contains a dictionary (now asynchronous) `AsyncDictionary<int, Machine> MachineMap` which maps unique machine ids to machine instances. Typically, few writes and many reads are performed on this dictionary. `ConcurrentDictionary` (which was used in the original P#) might be ideal for this, since it provides lock-free read access, and only potentially locks during write (but in our case the P# runtime guarantees that a single value is always stored only once).

The same can potentially be done for `MachineFactory` which uses a `SemaphoreSlim` to synchronise access to a cache from machine types to cached constructors: https://github.com/p-org/PSharp/blob/async-wip/Libraries/Core/Library/MachineFactory.cs#L26

###Removing TaskMap from production runtime
I removed the dependency to `TaskMap` in the production runtime (the bug-finding runtime still needs it). I think Akash you also mentioned this in a previous discussion. In general, it allows us to have one less dictionary to maintain during production (which is great!). However, this requires to remove support for the following P# runtime APIs:
```c#
MachineId GetCurrentMachineId();
async Task<Event> ReceiveEventAsync(params Type[] eventTypes);
```
These are mostly used from non-P# code. However, I think its fine to remove them, since the user can easily get around this (by e.g. passing the `MachineId` as parameter, providing a callback, etc).

###Other asynchronous APIs
Currently, the following P# machine APIs: `CreateMachine`, `Send`, `Monitor` and `Pop` have become `async`.

This is a bit counter-intuitive because (1) the user expectation for `CreateMachine` and `Send` is that they are already asynchronous (the P# runtime provides this) and (2) because `Monitor` and `Pop` must execute synchronously. I do not particularly like this design, but I exposed these methods as `async` because they are internally either awaiting a resource (e.g. the input queue) or awaiting another async method to complete (e.g. execute the `OnExit` action in the case of `Pop`). Using `async`/`await` in the code is like a virus, it propagates everywhere :-)

The rule is that the programmer **must** call these methods with `await` to comply with P# semantics. This could be easily checked with a lightweight static analysis.

The `CreateMachine` method could become again synchronous if we stop using the two asynchronous collections mentioned above and go back to a `ConcurrentDictionary` for `MachineMap` and `MachineFactory`. But I am a bit unsure about this point ... needs discussion.

###P# test entry point
The entry point to a P# test has changed to:
```c#
[Microsoft.PSharp.Test]
public static async Task Execute(IPSharpRuntime runtime)
{
  await runtime.CreateMachineAsync(typeof(Environment));
}
```
This could change back if we make `CreateMachineAsync` to become synchronous again. But I am a bit unsure about this point ... needs discussion.

##Testing

I believe that the bug-finding runtime (and scheduler) works as it is (with some modifications here and there, but nothing major) as long as the user follows some rules:

TODO