# Writing Mixed P# and C# code

If you are writing mixed C# and P# code (using P# syntax), and want to use Visual Studio for editing, you will find the following instructions useful. This will:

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

## Sample

See `Samples/VisualStudio/MixedCSharpPsharpEditing`

## To keep in mind

1. You still have to use `PSharpCompiler` and `PSharpTester` as before for deployment and testing of your program. **Do not** use the executable produced by Visual Studio for deployment. The `PSharpCompiler` does additional rewriting of the C# code to ensure correct  semantics. The above feature is only to ease development.
2. If you edit a type in a .psharp file and save the file, it will not automatically show up in the C# world. You’ll need to hit build first (it is fine even if the whole project doesn’t build).
 
