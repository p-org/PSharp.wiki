For some applications, it is useful to know which machine is processing an event derived from some user request. P# offers the notion of an _operations group_ that can be tracked automatically. The following `PSharpRuntime` APIs take an optional `Guid` parameter.

```C#
public abstract MachineId CreateMachine(Type type, Event e = null, Guid? operationGroupId = null);
public abstract void SendEvent(MachineId target, Event e, Guid? operationGroupId = null);
```

When the user passes a non-null operation group, the runtime takes care of propagating it. Each machine has a field that tracks its current operations-group:

```C#
Guid OperationGroupId;
```

The semantics of group tracking are as follows. When a user creates a machine `M` or sends an event to it and passes a non-null operations group `G`, then the machine's `OperationGroupId` is assigned `G`.
