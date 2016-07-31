# This page is under construction!

# Checking Liveness Properties using P# #

The presence of Monitors that have `hot` and `cold` states implicitly specifies two assertions. First, any terminated execution of the program must not have a monitor in the hot state. Second, the program should not have infinite executions in which the execution remains in a hot (or a non-cold) state infinitely often without transitioning to a cold state. 

While the former is a safety property and easily checked, the latter requires generation of infinite executions, which is not really possible in practice and we must resort to heuristics. In practice, the tester only looks for executions with a very long suffix that does not transition to a cold state. The definition of what is _long_ is where the user must be involved. 

The tester accepts a flag `/max-steps:N`. Using this flag, the user can say that the program is expected to execute around N steps. Executions substantially longer than N are treated as potential infinite executions. But what is a step and how does one estimate N? This happens using a few iterations of the tester. For example, consider the sample program in `Samples\PSharpAsLibrary\Raft`. Lets say we compile and test it as follows, where we conservatively set N as 100:

```
PSharpCompiler.exe /s:Samples.sln /p:Raft /t:test
PSharpTester.exe /test:Binaries\Debug\Raft.dll /i:10 /parallel:4 /sch:portfolio /max-steps:100
```

The tester will produce output, ending with something like the following:

```
... Found 0 bugs.
... Explored 40 schedules.
..... Hit max-steps bound of '100' in 87.50% schedules.
... Statistics from fair terminating schedules:
..... Instrumented 103 scheduling points (on average).
..... Instrumented 80 scheduling points (min).
..... Instrumented 152 scheduling points (max).
... Elapsed 11.5458421 sec.
. Done
```

Many (87.5%) executions hit the max-steps bound. This prompts us to increase the bound and try again. We increase to 1000, re-run the tester and this time get an output like:

```
... Found 0 bugs.
... Explored 40 schedules.
..... Hit max-steps bound of '1000' in 17.50% schedules.
... Statistics from fair terminating schedules:
..... Instrumented 283 scheduling points (on average).
..... Instrumented 193 scheduling points (min).
..... Instrumented 836 scheduling points (max).
... Elapsed 11.5458421 sec.
. Done
```

We hit the bound much fewer times. One can argue picking a max-steps bound that is very large. However, this will considerably slow down the tester and it will wait that much longer before killing an execution.

To understand this, we need to clarify the concept of fair scheduling.

## Fair and Unfair Scheduling