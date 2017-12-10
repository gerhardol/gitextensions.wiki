## How to build and test in Visual Studio
Visual Studio 2015 is required to buils, Community edition is sufficient. Later versions (i.e. 2017) may work too.

Synchronize and update all submodules using GitExtensions.

If you have never set up NuGet, open Visual Studio, and go to Tools > Options. Select "NuGet Package Manager". Be sure "Allow NuGet to download missing packages" and "Automatically check for missing packages during build" are checked.

Open GitExtensions.VS2015.sln.

Push F5 to build and run GitExtensions project.

### Building the installer
 * VS2015: Run <GitExtensions>\Setup\BuildInstallers.VS2015.cmd

 * Mono: Run <GitExtensions>\Setup\BuildInstallers.Mono.cmd

### Running tests
Install VS Extension "NUnit3 Test Adapter" to run the NUnit tests. Ctrl+R, A to run all tests in solution.

## How to build and test in Mono
Mono 4.4.0 or later is required, because it uses C# 4.6.1 compiler by default.
Refer to [Git Extensions on Linux](https://github.com/gitextensions/gitextensions/wiki/Git-Extensions-on-Linux) for details on how to build and debug on Linux.

## Images and Linux compatibility
Not all image formats are supported on Mono. PNG images with a color depth of 48 bpp will cause compiler errors. If you run into this problem you should convert all PNG images to 8 bpp.

This can be done using the following Linux commands:
<pre>
sudo apt-get install imagemagick
mogrify -depth 8 $(find -iname '*.png')
mogrify -depth 8 $(find -iname '*.PNG')
</pre>

### Running tests
Tests use NUnit under Mono.