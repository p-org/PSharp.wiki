# Writing Mixed P# and C# code
A useful convention when writing mixed C# and P# programs
is to write all machine and state declarations compactly in P# syntax. And write
the actual event handlers in C# syntax in a C# file to get full use of 
IDE features of VS, including debugging.

**Note:** that the below is required **only** if you want to write a P# program using the high-level syntax. If you simply want to use P# as a C# library, then skip this section and just reference the `Microsoft.PSharp.dll` from your `.csproj` file.

## Prerequisites
Build P# as described [here](https://github.com/p-org/PSharp/wiki/Build-Instructions).

## Sample
Set the environment variable `PSharpBinaries` to point to the `Psharp\Binaries` folder. Then
open `Samples/VisualStudio/MixedCSharpPsharpEditing/MixedCSharpPsharpEditing.sln`.

## Useful Instructions
You will find the following instructions useful. We already follow these in the sample indicated above. These instructions will:

- Allow the use of Intellisense in the C# world. You will even see types (such as events, machines, etc.) defined in the P# syntax.
- If you make compilation errors in P# code, Visual Studio will flag it.
- You can build directly from Visual Studio. No need to use `PSharpCompiler`.

## How to use
Update your csproj file to include a reference to psharp.targets as follows:
 
    <!-- This line will already be present towards the bottom of the csproj file -->
    <Import Project="$(MSBuildToolsPath)\Microsoft.CSharp.targets" /> 
    <!-- Insert this line -->
    <Import Project="$(PSharpBinaries)\PSharp.targets" /> 

Make sure that the environment variable `$(PSharpBinaries)` points to the `PSharp\Binaries` folder (absolute path). Or change the `$(PSharpBinaries)` to the path, if you do not want to use an environment variable.
 
Mark “Build Action” for all .psharp files to PSharp. See image:
![Setting Build Action to PSharp](https://github.com/p-org/PSharp/blob/master/Docs/Figures/BuildActionToPSharp.png)

## To keep in mind

1. Do a debug build for producing the `dll`/`exe` for testing. A release build should also be fine, but we have never tested `PSharpTester` with a release `dll` before.
2. If you edit a type in a .psharp file and save the file, it will not automatically show up in the C# world. You’ll need to hit build first (it is fine even if the whole project doesn’t build).
