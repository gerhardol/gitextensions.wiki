## How to build and test in VS2008, VS2010, VS2011
### Running tests

## How to build and test in Mono
Use xbuild. By default, MonoDevelop (and most mono devs) will use mcs but this is being overtaken by xbuild which is the Mono version of msbuild. It is the future of mono compilation. The mcs compiler may not build or link the assemblies properly and xbuild does a good job of this. If you are having linking or build errors that aren't related to the code itself, try building the solution with xbuild.

### Running tests
Tests are not available in Mono yet. They were written in the MSTest framework. My naive recommendation would be to use nunit for unit tests so we are not tied down to Microsoft tools.