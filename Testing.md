# P# Tester

The P# tester can be used to systematically test a P# program to find safety property and liveness property violations (specified by the user). The P# tester achieves this by serializing the execution of an asynchronous P# program, taking control of the underlying machine scheduler and exploring interleavings.

The P# tester can test a P# program (dll) that was previously compiled using the P# compiler (or some other custom build system). To invoke the tester use the following command:

```
.\PSharpTester.exe /test:${DLL_PATH}\${DLL_NAME}.dll
```

Where ${DLL\_PATH} is the path to your P# program and ${DLL\_NAME} is the name of your P# program.

## Testing Options

To see the **list of available command line options** use the flag `/?`. Note that there are many other (experimental) options, which are not shown yet in the help menu (e.g. because they are considered unstable or non-mainstream).

You can optionally give the **number of testing iterations** to perform using `/i:N` (N > 1). If this flag is not provided, the tester will perform 1 iteration by default.

You can also provide a **timeout**, by providing the flag `/timeout:N` (N > 0, with N specifying how many seconds before the timeout). If no iterations are specified (thus the default number of iterations is used), then the tester will perform testing iterations until the timeout is reached.

## Parallel and Portfolio Testing

The P# tester supports **parallel** and **portfolio** testing.

To enable parallel testing, you must run `PSharpTester.exe`, and provide the flag `/parallel:N` (N > 1, with N specifying the number of parallel testing processes to be spawned). By default, the tester spawns the same testing process multiple times (using different random seeds).

To enable portfolio testing, you must run `PSharpTester.exe` in parallel (as specified above), and also provide the flag `/sch:portfolio`. Portfolio testing currently spawns N (depending on `/parallel:N`) testing processes that use a collection of randomized exploration strategies (including fuzzing with different seeds, and probabilistic prioritized exploration).