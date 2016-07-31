# Code Coverage

Standard code coverage tools record lines executed by test cases. We additionally define the metric _P# Event Coverage_. 

A tuple `(M, S, E)` is said to be _defined_ if state S of machine M is prepared to receive an event of type E, i.e., it has an action defined for the event. 

A tuple `(M, S, E)` is said to be _covered_ by a test run if state S of machine M actually dequeues an event of type E.

Event coverage is the number of tuples covered divided by the number of tuples defined in the program.

The higher this metric, the better testing exercised asynchrony in the program. As with other coverage metrics, obtaining 100% coverage may be unrealistic as it depends on the particular test harness.

# Usage

Pass the flag `/coverage-report` to `PSharpTester`. This will output, at the end of testing, a file in the Output directory with the suffix `.coverage.txt`. This file contains the Event Coverage metric along with a breakdown per machine and per state, along with other useful coverage information.

# Coverage Visualization

P# offers a way to pictorially inspect a program. It works by gathering execution traces from the P# Tester and displaying it in DGML format. `

To use it, simply pass the flag `/visualize` to `PSharpTester`. This will produce a file in the DGML format in the `Output` folder, alongside the DLL that was tested. Open the file using Visual Studio. It captures machines, states and transitions witness during the testing of the program. The file also contains inter-machine transitions. These transitions are usually auto-hidden when opened in Visual Studio, but visible when one clicks on a state.

## Example

Go to the folder `Samples\PSharpAsLibrary`. Build and test the `PingPong` sample.

``````
.\PSharpCompiler.exe /s:Samples.sln /p:PingPong /t:test
.\PSharpTester.exe /test:Binaries\Debug\PingPong.dll /i:10 /visualize
``````

Open the file `Binaries\Debug\Output\PingPong.dgml`

![](https://github.com/p-org/PSharp/blob/master/Docs/Figures/PingPongVisualization.PNG)