# The P# Programming Guide

P# is built on top of the [Roslyn](https://github.com/dotnet/roslyn) compiler and provides new C# language primitives (which are largely based on Microsoft's [P](https://github.com/p-org/P) programming language) for creating machines, sending events from one machine to another, and writing assertions about system properties.

Each machine has an input queue, states, state transitions, event handlers, fields and methods. Machines run concurrently with each other, each executing an event handling loop that dequeues an event from the input queue and handles it by executing a sequence of operations. Each operation might update a field, create a new machine, or send an event to another machine.

In P#, create machine operations and send operations are non-blocking. In the case of a send operation the message is simply enqueued into the input queue of the target machine.

## Different ways to use P#
There are many different ways that someone can use P# to test existing systems, or build new highly-reliable ones:
- P# can be used just for systematically testing an existing message-passing system, by modeling its environment (e.g. a client) and/or components of the system.
- The _surface syntax_ of P# can be used to write an entire system from scratch (see an example [here](https://github.com/p-org/PSharp/blob/master/Samples/PingPong/PingPong.PSharpLanguage/Server.psharp)). The surface P# syntax directly extends C# with new language constructs, which allows for rapid prototyping. However, to use the surface syntax, a developer has to use the P# compiler, which is built on top of Roslyn. The main disadvantage of this approach is that P# does not yet fully integrate with the Visual Studio integrated development environment (IDE), although we are actively working on this (see [here](https://github.com/p-org/PSharp/issues/128)), and thus does not support high-productivity features such as IntelliSense (e.g. for auto-completition and automated refactoring).
- P# can be used as a C# library to write an entire system from scratch (see an example [here](https://github.com/p-org/PSharp/blob/master/Samples/PingPong/PingPong.PSharpLibrary/Server.cs)). This approach is slightly more verbose than the above, but allows full integration with Visual Studio. Note that most examples in this guide will use the P# surface syntax, since it is less verbose.

In this guide, we will show how to write a program using the high-level P# syntax, but the same principles apply when using P# as a C# library (we show the example program using the P# library below).

## Basic features of a P# program
A P# program is a collection of `event` and `machine` declarations and, optionally, other top-level C# declarations, such as `class` and `struct`. All top-level declarations must be declared inside a `namespace`, as in C#. If someone uses the P# high-level syntax, then events and machines must be declared inside a `.psharp` file, while C# top-level declarations must be declared in a `.cs` file. On the other hand, if someone uses P# as a C# library, all the code must be written inside a `.cs` file.

State machines are first-class citizens of the P# language and can be declared in the following way:
```
machine Server { ... }
```

The above code snippet declares a P# machine named `Server`. Machine declarations are similar to class declarations in C#, and thus can contain an arbitrary number of fields and methods. For example, the below code snippet declares the field `client` of type `machine`. An object of this type contains a reference to a machine instance.

```
machine Server {
  machine client;
}
```

The main difference between a class and a machine declaration is that the latter must also declare one or more _states_:
```
machine Server {
  machine client;
  start state Init { ... }
  state Active { ... }
}
```

The above declares two states in the `Server` machine: `Init` and `Active`. The P# developer must use the `start` modifier to declare an _initial_ state, which will be the first state that the machine will transition to upon instantiation. In this example, the `Init` state has been declared as the initial state of `Server`. Note that only a single state is allowed to be declared as an initial per machine. A `state` declaration can optionally contain a number of state-specific actions, as seen in the following code snippet:

```
state SomeState {
  entry { ... }
  exit { ... }
}
```

A code block indicated by `entry { ... }` denotes an action that will be executed when the machine transitions to the state, while a code block indicated by `exit { ... }` denotes an action that will be executed when the machine leaves the state. Actions in P# are essentially C# methods with no input parameters and `void` return type. P# actions can contain arbitrary P# and C# statements. However, since we want to explicitly declare all sources of asynchrony using P#, we only allow the use of _sequential_ C# code inside a P# machine, with [some exceptions](https://github.com/p-org/PSharp/wiki/Object-Sharing-in-P%23). In practice, we just _assume_ that the C# code is sequential, as it would be very challenging to impose this rule in real life programs.

An example of an `entry` action is the following:
```
entry {
  this.client = create(Client);
  send(this.client, Config, this);
  send(this.client, Ping);
  raise(Unit);
}
```

The above action contains the three most important P# statements. The `create` statement is used to create a new instance of the `Client` machine. A reference to this instance is stored in the `client` field. Next, the `send` statement is used to send an event (in this case the events `Config` and `Ping`) to a target machine (in this case the machine whose address is stored in the field `client`).

When an event is being sent, it is enqueued in the event queue of the target machine, which can then dequeue the received event, and handle it asynchronously from the sender machine. Finally, the `raise` statement is used to send an event to the caller machine (i.e. to itself). Like calling a `send`, when a machine raises an event, it still continues execution of the enclosing code block. However, when the current machine action finishes, instead of dequeuing from the inbox, the machine immediately handles the raised event.

In P#, events (e.g. `Ping`, `Unit` and `Config` in the above example) can be declared as follows:
```
event Ping;
event Unit;
event Config (target: machine);
```

A P# machine can send data (scalar values or references) to a target machine, as the payload of an event. Such an event must specify the type of the payload in its declaration (as in the case of the `Config` event above). A machine can also send data to itself (e.g. for processing in a later state) using `raise`.

In the previous example, the `Server` machine sends `this` (i.e. a reference to the current machine instance) to the `client` machine. The receiver (in our case `client`) can retrieve the sent data by using the keyword `trigger` (or `ReceivedEvent` when using P# as a C# library), which is a handle to the received event, casting `trigger` to the expected event type (in this case `Config`), and then accessing the payload as a field of the received event.

As discussed earlier, the `create` and `send` statements are non-blocking. The P# runtime will take care of all the underlying asynchrony using the Task Parallel Library and, thus, the developer does not need to explicitly create and manage tasks.

Besides the `entry` and `exit` declarations, all other declarations inside a P# state are related to _event-handling_, which is a key feature of P#. An event-handler declares how a P# machine should _react_ to a received event. One such possible reaction is to create one or more machine instances, send one or more events, or process some local data. The two most important event-handling declarations in P# are the following:
```
state SomeState {
  on Unit goto AnotherState;
  on Pong do SomeAction;
}
```

The declaration `on Unit goto AnotherState` indicates that when the machine receives the `Unit` event in `SomeState`, it must handle `Unit` by exiting the state and transitioning to `AnotherState`. The declaration `on Pong do SomeAction` indicates that the `Pong` event must be handled by invoking the action `SomeAction`, and that the machine will remain in `SomeState`.

P# also supports _anonymous_ event-handlers. For example, the declaration `on Pong do { ... }` is an anonymous event-handler, which states that the block of statements between the braces must be executed when event `Pong` is dequeued. Each event can be associated with at most one handler in a particular state of a machine. If a P# machine is in a state `SomeState` and dequeues an event `SomeEvent`, but no event-handler is declared in `SomeState` for `SomeEvent`, then P# will throw an appropriate exception.

Besides the above event-handling declarations, P# also provides the capability to _defer_ and _ignore_ events in a particular state:
```
state SomeState {
  defer Ping;
  ignore Unit;
}
```

The declaration `defer Ping` indicates that the `Ping` event should not be dequeued while the machine is in the state `SomeState`. Instead, the machine should skip over `Ping` (without dropping `Ping` from the queue) and dequeue the next event that is not being deferred. The declaration `ignore Unit` indicates that whenever `Unit` is dequeued while the machine is in `SomeState`, then the machine should drop `Unit` without invoking any action.

P# also supports specifying invariants (i.e. assertions) on the local state of a machine. The developer can achieve this by using the `assert` statement, which accepts as input a predicate that must always hold in that specific program point, e.g. `assert(k == 0)`, which holds if the integer `k` equals to `0`.

## A Simple example program
The following P# program shows a `Client` machine and a `Server` machine that communicate asynchronously by exchanging `Ping` and `Pong` events:
```
namespace PingPong {
  event Ping; // Client sends this event to the Server
  event Pong; // Server sends this event to the Client
  event Unit; // Event used for local transitions
  
  // Event used for configuration, can take a payload
  event Config (target: machine);
  
  machine Server {
    machine client;
  
    start state Init {
      entry {
        // Instantiates the Client
        this.client = create(Client);
        // Sends event to client to configure it
        send(this.client, Config, this);
        raise(Unit); // Sends an event to itself
      }
      
      on Unit goto Active; // Performs a state transition
    }
  
    state Active {
      on Ping do {
        // Sends a Pong event to the Client
        send(this.client, Pong);
      };
    }
  }
  
  machine Client {
    machine server;
  
    start state Init {
      on Config do Configure; // Handles the event
      on Unit goto Active; // Performs a state transition
    }
    
    void Configure() {
      // Receives reference to Server
      this.server = (trigger as Config).target;
      raise(Unit); // Sends an event to itself
    }
  
    state Active {
      entry {
        SendPing();
      }
      on Pong do SendPing;
    }
  
    void SendPing() {
      // Sends a Ping event to the Server
      send(this.server, Ping);
    }
  }
  
  public class HostProgram {
    static void Main(string[] args) {
      PSharpRuntime.Create().CreateMachine(typeof(Server));
      Console.ReadLine();
    }
  }
}
```

In the above example, the program starts by creating an instance of the `Server` machine. The implicit constructor of each P# machine initializes the internal to the P# runtime data of the machine, including the event queue, a set of available states, and a map from events to event-handlers per state.

After the `Server` machine has initialized, the P# runtime executes the `entry` action of the initial (`Init`) state of `Server`, which first creates an instance of the `Client` machine, then sends the event `Config` to the `Client` machine, with the `this` reference as a payload, and then raises the event
`Unit`. As mentioned earlier, when a machine calls `raise`, it bypasses the queue and first handles the raised event. In this case, the `Server` machine handles `Unit` by transitioning to the `Active` state.

`Client` starts executing (asynchronously) when it is created by `Server`. The `Client` machine stores the received payload (which is a reference to the `Server` machine) in the `server` field, and then raises `Unit` to transition to the `Active` state. In the new state, `Client` calls the `SendPing` method to send a `Ping` event to `Server`. In turn, the `Server` machine dequeues `Ping` and handles it by sending a `Pong` event to `Client`, which subsequently responds by sending a new `Ping` event to `Server`. This asynchronous exchange of `Ping` and `Pong` events continues indefinitely.

## Entry point to a P# program
Because P# is built on top of the C# language, the entry point of a P# program (i.e. the first machine that the P# runtime will instantiate and execute) must be explicitly declared inside a host C# program (typically in the `Main` method), as follows:
```c#
using Microsoft.PSharp;
public class HostProgram {
  static void Main(string[] args) {
    PSharpRuntime.Create().CreateMachine(typeof(Server));
    Console.ReadLine();
  }
}
```


The developer must first import the P# runtime library (`Microsoft.PSharp.dll`), then create a `PSharpRuntime` instance, and finally invoke the `CreateMachine` runtime method to instantiate the first P# machine (`Server` in the above example).

The `CreateMachine` method is part of the .NET interoperability API (a set of methods for calling P# from native C# code) that is exposed by `PSharpRuntime`. This method accepts as a parameter the type of the machine to be instantiated, and returns an object of the `MachineId` type, which contains a reference to the created P# machine. Because `CreateMachine` is an asynchronous method, we call the `Console.ReadLine` method, which pauses the main thread until a console input has been given, so that the host C# program does not exit prematurely.

The `PSharpRuntime` .NET interoperability API also provides the `SendEvent` method for sending events to a P# machine from native C#. This method accepts as parameters an object of type `MachineId`, an event and an optional payload. Although the developer has to use `CreateMachine` and `SendEvent` to call P# code from native C#, the opposite is straightforward, as it only requires accessing a C# object from P# code.

## Using P# as a C# library
The above example can be written using P# as a C# library as follows:
```c#
using System;
using Microsoft.PSharp;

namespace PingPong {
  class Unit : Event { }
  class Ping : Event { }
  class Pong : Event { }
  
  class Config : Event {
    public MachineId Target;
    public Config(MachineId target) : base() {
      this.Target = target;
    }
  }
  
  class Server : Machine {
    MachineId Client;
    
    [Start]
    [OnEntry(nameof(InitOnEntry))]
    [OnEventGotoState(typeof(Unit), typeof(Active))]
    class Init : MachineState { }
    
    void InitOnEntry() {
      this.Client = this.CreateMachine(typeof(Client));
      this.Send(this.Client, new Config(this.Id));
      this.Raise(new Unit());
    }
    
    [OnEntry(nameof(ServerActiveEntry))]
    [OnEventDoAction(typeof(Pong), nameof(SendPing))]
    class Active : MachineState { }

    void ServerActiveEntry()
    {
      this.SendPing();
    }
    
    void SendPing() {
      this.Send(this.Client, new Ping());
    }
  }
  
  class Client : Machine {
    MachineId Server;
    
    [Start]
    [OnEventGotoState(typeof(Unit), typeof(Active))]
    [OnEventDoAction(typeof(Config), nameof(Configure))]
    class Init : MachineState { }
    
    void Configure() {
      this.Server = (this.ReceivedEvent as Config).Target;
      this.Raise(new Unit());
    }
    
    [OnEventDoAction(typeof(Ping), nameof(SendPong))]
    class Active : MachineState { }
    
    void SendPong() {
      this.Send(this.Server, new Pong());
    }
  }
  
  public class Program {
    static void Main(string[] args) {
      Console.WriteLine("Starting machines...");
      var configuration = Configuration.Create().WithVerbosityEnabled(1);
      var runtime = PSharpRuntime.Create(configuration);
      runtime.CreateMachine(typeof(Server));
      Console.ReadLine();
    }
  }
}
```

The programmer can use P# as a library by importing the `Microsoft.PSharp.dll` library. A P# machine can be declared by creating a C# `class` that inherits from the type `Machine` (provided by the P# library). A state can be declared by creating a `class` that inherits from the type `MachineState`. This state class must be nested inside a machine class (no other class besides a state can be nested inside a machine class). The start state can be declared using the `[Start]` attribute.

A state transition can be declared using the `[OnEventGotoState(...)]` attribute, where the first argument of the attribute is the type of the received event and the second argument is the type of the target state. An optional third argument, is a string that denotes the name of the method to be executed after exiting the state and before entering the new state. Likewise, an action handler can be declared using the `[OnEventDoAction(...)]` attribute, where the first argument of the attribute is the type of the received event and the second argument is the name of the action to be executed. All P# statements (e.g. `send` and `raise`) are exposed as method calls of the `Machine` and `MachineState` classes.

## Advanced features of P#
The following is a discussion of more advanced features of P#, such as explicit termination of machines, modeling components and the environment of a system, and specifying safety and liveness properties.

### Explicit termination of P# machines
In order to terminate a P# machine explicitly, it must dequeue a special event named `halt`, which is provided by P# (the user cannot declare it). A `halt` event (`Halt` when using P# as a library) can be raised and/or sent to another machine. Termination of a machine due to an unhandled `halt` event is valid behavior (the P# runtime does not report an error). From the point of view of formal operational semantics, a halted machine is fully receptive and consumes any event that is sent to it. The P# runtime implements this semantics efficiently by cleaning up resources allocated to a halted machine and recording that the machine has halted. An event sent to a halted machine is simply dropped. A halted machine cannot be restarted; it remains halted forever.

### Modeling system components using P#

![](https://github.com/p-org/PSharp/blob/master/Docs/Figures/Manual/example_code.png)

The above figure presents the pseudocode of a simple distributed storage system that was contrived for the purposes of explaining our P# testing methodology. The system consists of a client, a server and three storage nodes (SNs). The client sends the server a `ClientReq` message that contains data to be replicated (`DataToReplicate`), and then waits to get an acknowledgement (by calling the `receive` method) before sending the next request. When the server receives `ClientReq`, it first stores the data locally (in the `Data` field), and then broadcasts a `ReplReq` message to all SNs. When an SN receives `ReplReq`, it handles the message by storing the received data locally (by calling the `store` method). Each SN has a timer installed, which sends periodic `Timeout` messages. Upon receiving `Timeout`, an SN sends a `Sync` message to the server that contains the storage log. The server handles the `Sync` message by calling the `isUpToDate` method to check if the SN log is up-to-date. If it is not, the server sends a repeat `ReplReq` message to the outdated SN. If the SN log is up-to-date, then the server increments a replica counter by one. Finally, when there are three replicas available, the server sends an `Ack` message to the client.

There are two bugs in this example. The first bug is that the server does not keep track of unique replicas. The replica counter increments upon each up-to-date `Sync`, even if the syncing SN is already considered a replica. This means that the server might send an `Ack` message when fewer than three replicas exist, which is erroneous behaviour. The second bug is that the server does not reset the replica counter to 0 upon sending an `Ack` message. This means that when the client sends another `ClientReq` message, it will never receive `Ack`, and thus block indefinitely. To systematically test this example, the developer must first create a P# test harness, and then specify the correctness properties of the system.

The following figure illustrates a test harness that can find the above two bugs.

![](https://github.com/p-org/PSharp/blob/master/Docs/Figures/Manual/example_harness.png)

Each box in the figure represents a concurrently running P# machine, while an arrow represents an event being sent from one machine to another. We use three kinds of boxes: (i) a box with rounded corners and thick border denotes a real component wrapped inside a P# machine; (ii) a box with thin border denotes a modelled component; and (iii) a box with dashed border denotes a special P# machine used for safety or liveness checking (see below).

We do not model the server component since we want to test its actual implementation. The server is wrapped inside a P# machine, which is responsible for (i) sending the system messages (as payload of a P# event) via the P# `send(...)` method, instead of the real network, and (ii) delivering received messages to the wrapped component. We model the SNs so that they store data in memory rather than on disk (which can be inefficient during testing). We also model the client so that it can drive the system by repeatedly sending a nondeterministically generated `ClientReq`, and then waiting for an `Ack` event. Finally, we model the timer so that P# takes control of all time-related nondeterminism in the system. This allows the P# testing engine to control when a `Timeout` event will be sent to the SNs during testing, and (systematically) explore different schedules.

P# uses object-oriented language features such as interfaces and dynamic method dispatch to connect the real code with the modelled code. Developers in industry are used to working with such features, and heavily employ them in testing production systems. In our experience, this significantly lowers the bar for engineering teams inside Microsoft to embrace P# for testing.

### Writing safety properties
Safety property specifications generalize the notion of source code assertions; a safety property violation is a finite trace leading to an erroneous state. P# supports the usual assertions for specifying safety properties that are local to a P# machine, and also provides a way to specify global assertions in the form of a _safety monitor_, a special P# machine that can receive, but not send, events.

A safety monitor maintains local state that is modified in response to events received from ordinary (non-monitor) machines. This local state is used to maintain a history of the computation that is relevant to the property being specified. An erroneous global behaviour is flagged via an assertion on the private state of the safety monitor. Thus, a monitor cleanly separates the instrumentation state required for specification (inside the monitor) from the program state (outside the monitor).

The first bug in the above example is a safety bug. To find it, the developer can write a safety monitor that contains a map from unique SN ids to a Boolean value, which denotes if the SN is a replica or not. Each time an SN replicates the latest data, it notifies the monitor to update the map. Each time the server issues an `Ack`, it also notifies the monitor. If the monitor detects that an `Ack` was sent without three replicas actually existing, a safety violation is triggered. The following code snippet shows the P# source code for this safety monitor:

```
monitor SafetyMonitor {
  // Map from unique SNs ids to a boolean value
  // that denotes if a node is replica or not
  Dictionary<int, bool> replicas;

  start state Checking {
    entry {
      var node_ids = (HashSet<int>)payload;
      this.replicas = new Dictionary<int, bool>();
      foreach (var id in node_ids) {
        this.replicas.Add(id, false);
      }
    }
    
    // Notification that the SN is up-to-date
    on NotifyUpdated do {
      var node_id = (int)payload;
      this.replicas[node_id] = true;
    };
    
    // Notification that the SN is out-of-date
    on NotifyOutdated do {
      var node_id = (int)payload;
      this.replicas[node_id] = false;
    };
    
    // Notification that an Ack was issued
    on NotifyAck do {
      // Assert that 3 replicas exist
      assert(this.replicas.All(n => n.Value));
    };
  }
}
```

### Writing liveness properties
Liveness property specifications generalize nontermination; a liveness property violation is an infinite trace that exhibits lack of progress. Typically, a liveness property is specified via a temporal logic formula. We take a different approach and allow the developers to write a _liveness monitor_. Similar to a safety monitor, a liveness monitor can receive, but not send, events.

A liveness monitor contains two special states: the _hot_ and the _cold_ state. The hot state denotes a point in the execution where progress is required, but has not happened yet; e.g. a node has failed, but a new one has not launched yet. A liveness monitor transitions to the hot state when it is notified that the system must make progress. A liveness monitor leaves the hot state and enters the cold state when it is notified that the system has progressed. An infinite execution is erroneous if the liveness monitor stays in the hot state for an infinitely long period of time. Our liveness monitors can encode arbitrary temporal logic properties.

A liveness property violation is witnessed by an _infinite_ execution in which all concurrently executing P# machines are _fairly_ scheduled. Since it is impossible to generate an infinite execution by executing a program for a finite amount of time, our implementation of liveness checking in P# approximates an infinite execution using several heuristics. In this work, we consider an execution longer than a large user-supplied bound as an "infinite" execution. Note that checking for fairness is not relevant when using this heuristic, due to our pragmatic use of a large bound.

The second bug in the above example is a liveness bug. To detect it, the developer can write a liveness monitor that transitions from a hot state, which denotes that the client sent a `ClientReq` and waits for an `Ack`, to a cold state, which denotes that the server has sent an `Ack` in response to the last `ClientReq`. Each time a server receives a `ClientReq`, it notifies the monitor to transition to the hot state. Each time the server issues an `Ack`, it notifies the monitor to transition to the cold state. If the monitor is in a hot state when the bounded infinite execution terminates, a liveness violation is triggered. The following code snippet shows the P# source code for this liveness monitor:

```
monitor LivenessMonitor {
  start hot state Progressing {
    // Notification that the server issued an Ack
    on NotifyAck do {
      raise(Unit);
    };
    on Unit goto Progressed;
  }
  
  cold state Progressed {
    // Notification that server received ClientReq
    on NotifyClientRequest do {
      raise(Unit);
    };
    on Unit goto Progressing;
  }
}
```

## Sample P# programs
We provide a collection of samples that show how to use the P# framework to build and systematically test asynchronous, event-driven applications. The P# samples are available in the Git repository, under the Samples directory.

You can read more [here](https://github.com/p-org/PSharp/tree/master/Samples).