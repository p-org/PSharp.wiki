# Building the P# Project

1. Get Visual Studio 2015 (required for Microsoft Roslyn).
2. Clone this project and compile using VS2015.

Optional: Get the [Visual Studio 2015 SDK](https://www.microsoft.com/en-us/download/details.aspx?id=46850) to be able to compile the P# visual studio extension (syntax highlighting). Only for the high-level P# language.

# Running the tests

To run all available unit-tests, execute the following powershell script (available in the `Tests` directory):
```
.\Tests\run-tests.ps1
```
To run only a specific category of unit-tests, use the `-test` option to specify the category name:
```
.\Tests\run-tests.ps1 -test core
```