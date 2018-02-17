## How to build and test in Visual Studio
Visual Studio 2017 is required to build master, Community edition is sufficient.

Synchronize and update all submodules using GitExtensions.

If you have never set up NuGet, open Visual Studio, and go to Tools > Options. Select "NuGet Package Manager". Be sure "Allow NuGet to download missing packages" and "Automatically check for missing packages during build" are checked.

Open GitExtensions.sln.

Push F5 to build and run GitExtensions project.

### Building the installer
 * Run <GitExtensions>\Setup\BuildInstallers.cmd

### Running tests
Install VS Extension "NUnit3 Test Adapter" to run the NUnit tests. Ctrl+R, A to run all tests in solution.

### VS2015
VS2015 can be used for 2.51 and older.

C#7 features are used so VS2015 could be used with Build Tools 2017 and NuGet package Microsoft.Net.Compilers, but this is not supported by default. There is some discussions in #4475. 

## Mono
Mono is removed in master, available for 2.51 and older branches.

See [Git Extensions on Linux Mono](Git-Extensions-on-Linux-Mono) with Mono.
