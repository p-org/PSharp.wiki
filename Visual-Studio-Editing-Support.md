# Writing Mixed P# and C# code

P# fully interoperates with C#. The P# compiler works by generating C# code and then
using the C# compiler. A useful convention when writing mixed C# and P# programs
is to write all machine and state declarations compactly in P# syntax. And write
the actual event handlers in C# syntax in a C# file to get full use of 
Intllisense and other IDE features of VS including debugging.

## Sample

Please set the environment variable `PSharpBinaries` to point to the `Psharp\Binaries` folder. Then
open `Samples/VisualStudio/MixedCSharpPsharpEditing/MixedCSharpPsharpEditing.sln`.

## Useful Instructions

You will find the following instructions useful. We already follow these in the sample indicated above. These instructions will:

- Allow the use of Intellisense in the C# world. You will even see types (such as events, machines, etc.) defined in the P# syntax.
- If you make compilation errors in P# code, Visual Studio will flag it.

## How to use

Make sure that the environment variable PSharpBinaries points to the “psharp\binaries” folder (absolute path).

Update your csproj file to include a reference to psharp.targets as follows:
 
    <!-- This line will already be present towards the bottom of the csproj file -->
    <Import Project="$(MSBuildToolsPath)\Microsoft.CSharp.targets" /> 
    <!-- Insert this line -->
    <Import Project="$(PSharpBinaries)\PSharp.targets" />       
 
Mark “Build Action” for all .psharp files to PSharp. See image:
![Setting Build Action to PSharp](https://github.com/p-org/PSharp/blob/master/Docs/BuildActionToPSharp.png)



## To keep in mind

1. You still have to use `PSharpCompiler` and `PSharpTester` as before for deployment and testing of your program. **Do not** use the executable produced by Visual Studio for deployment. The `PSharpCompiler` does additional rewriting of the C# code to ensure correct  semantics. The above feature is only to ease development.
2. If you edit a type in a .psharp file and save the file, it will not automatically show up in the C# world. You’ll need to hit build first (it is fine even if the whole project doesn’t build).
 
