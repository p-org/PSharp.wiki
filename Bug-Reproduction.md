# P# Replayer

The P# replayer can be used to deterministically reproduce and debug buggy executions (found by `PSharpTester.exe`). To invoke the replayer use the following command:

```
.\PSharpReplayer.exe /test:${DLL_PATH}\${DLL_NAME}.dll /replay:${SCHEDULE_TRACE_PATH}\${SCHEDULE_TRACE_NAME}.schedule
```

Where `${SCHEDULE_TRACE_PATH}` is the path to the buggy schedule trace (dumped by `PSharpTester.exe`) and `${SCHEDULE_TRACE_NAME}` is the name of the buggy schedule trace.

You can attach the Visual Studio debugger on this buggy execution, to get the familiar VS debugging experience, by using `/break`. When using this flag, P# will automatically instrument a breakpoint when the bug is found. You can also insert your own breakpoints in the source code.

To see the available command line options use the option `/?`.