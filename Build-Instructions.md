## How to build and test in VS2010 and VS2012
Open GitExtensions.VS2010.sln or GitExtensions.VS2012.sln and run GitExtensions project.

### Running tests
You should use VS Professional or better for running tests. Ctrl+R, A to run all tests in solution.

## How to build and test in Mono
Mono 2.10 or better required, because it use by default C# 4.0 compiler.

If you use old Mono:
> Use xbuild. By default, MonoDevelop (and most mono devs) will use mcs but this is being overtaken by xbuild which is the Mono version of msbuild. It is the future of mono compilation. The mcs compiler may not build or link the assemblies properly and xbuild does a good job of this. If you are having linking or build errors that aren't related to the code itself, try building the solution with xbuild.

## Images and linux compatibility
Not all image formats are supported on mono. Png images with a color depth of 48bpp will cause compiler errors. If you run into this problem you should convert all png images to 8bpp.

This can be done using the following Linux commands:
<pre>
sudo apt-get intall imagemagic
mogrify -depth 8 $(find -iname '*.png')
mogrify -depth 8 $(find -iname '*.PNG')
</pre>

### Running tests
Tests use NUnit under Mono.