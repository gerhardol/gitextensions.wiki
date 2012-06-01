## How to build and test in VS2010 and VS2012
Open GitExtensions.VS2010.sln or GitExtensions.VS2012.sln and run GitExtensions project.

### Running tests
You should use VS Professional or better for running tests. Ctrl+R, A to run all tests in solution.

## How to build and test in Mono
Use xbuild. By default, MonoDevelop (and most mono devs) will use mcs but this is being overtaken by xbuild which is the Mono version of msbuild. It is the future of mono compilation. The mcs compiler may not build or link the assemblies properly and xbuild does a good job of this. If you are having linking or build errors that aren't related to the code itself, try building the solution with xbuild.

### Running tests
Tests use NUnit under Mono.