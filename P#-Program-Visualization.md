# Program Visualization

P# offers a way to pictorially inspect a program. It works by gathering execution traces from the P# Tester and displaying it in DGML format. 

To use it, simply pass the flag `/visualize` to `PSharpTester`. This will produce a file in the DGML format in the `Output` folder, alongside the DLL that was tested. Open the file using Visual Studio. It captures machines, states and transitions witness during the testing of the program. The file also contains inter-machine transitions. These transitions are usually auto-hidden when opened in Visual Studio, but visible when one clicks on a state.

## Example

Go to the folder `Samples\PSharpAsLibrary`. Build and test the `PingPong` sample.

``````
.\PSharpCompiler.exe /s:Samples.sln /p:PingPong /t:test
.\PSharpTester.exe /test:Binaries\Debug\PingPong.dll /i:10 /visualize
``````

Open the file `Binaries\Debug\Output\PingPong.dgml`

![](https://github.com/p-org/PSharp/blob/master/Docs/Figures/PingPongVisualization.PNG)