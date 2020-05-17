## Tested on:
* Ubuntu 16.04
* Mono 4.6.1
* Git 2.7.4
* KDiff3 0.9.98
* GitExtensions 2.49RC2

## Installation

1. Install [git](https://git-scm.com/): `sudo apt install git`<br/>
check git: `git --version`<br/>
![git version 2.7.4](http://joxi.ru/V2VwdQf0bwZkAv.jpg)

2. Install mergetool [kdiff3](http://kdiff3.sourceforge.net/): `sudo apt install kdiff3`<br/>
check Kdiff3: `kdiff3 --version`<br/>
![Kdiff3: 0.9.98 (64 bit)](http://joxi.ru/Vm6N9qhxGyaJmZ.jpg)

3. Install [Mono](http://www.mono-project.com/) to run GitExtensions. Version should be [5.14 or above](https://twitter.com/IgorRussKie/status/1054344941042712576))<br/>
[Add repository](http://www.mono-project.com/docs/getting-started/install/linux/ ) to install the latest version of Mono<br/>
`sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF`<br/>
`echo "deb http://download.mono-project.com/repo/debian wheezy main" | sudo tee /etc/apt/sources.list.d/mono-xamarin.list`<br/>
`sudo apt update`<br/>
install: `sudo apt install mono-complete`<br/>
check: `mono --version`<br/>
![Mono JIT compiler version 4.6.1](http://joxi.ru/eAOwRpf4MJVyAo.jpg)

4. Install GitExtensions<br/>
Download  [GitExtensions-2.51.05-Mono.zip](https://github.com/gitextensions/gitextensions/releases/download/v2.51.05/GitExtensions-2.51.05-Mono.zip) from [GitExtensions v2.51.05 release](https://github.com/gitextensions/gitextensions/releases/tag/v2.51.05) for Linux.<br/>
Unzip to any folder

5. ❗ Delete `.\Plugins\BitBucket.dll`

5. Start GitExtensions<br/>
Open GitExtensions folder and double click GitExtensions.exe<br/>
If error occurred, then open terminal and execute the following command. 
`sh gitext.sh` 
when you first start you will see a language selection<br/>
![select language](http://joxi.ru/ZrJwd8f1Xaxemj.jpg)

6. Configuring GitExtensions<br/>
![check list](http://joxi.ru/KAgwPvfgQo8bAl.jpg)<br/>
`1. and 2.` Your name and email<br/>
`3.` Editor default GitExtensions<br/>
`4.` kdiff3<br/>
`5.` /usr/bin/kdiff3<br/>
`7. and 8.` as 4. and 5. <br/>
`9.` Whatever you prefer<br/>
`10.` Unicode (UTF-8)<br/>
![Setting GitExtension](http://joxi.ru/KAgwPvfgQolbAl.jpg)

DONE

## Building

The Windows page may have more information:
see [Build Instructions](Build-Instructions) with Mono

### Building the installer
 * Run <GitExtensions>\Setup\BuildInstallers.Mono.cmd

### How to build and test in Mono
Mono 4.4.0 or later is required, because it uses C# 4.6.1 compiler by default.
Refer to [Git Extensions on Linux](https://github.com/gitextensions/gitextensions/wiki/Git-Extensions-on-Linux-Mono) for details on how to build and debug on Linux.

### Images and Linux compatibility
Not all image formats are supported on Mono. PNG images with a color depth of 48 bpp will cause compiler errors. If you run into this problem you should convert all PNG images to 8 bpp.

This can be done using the following Linux commands:
<pre>
sudo apt-get install imagemagick
mogrify -depth 8 $(find -iname '*.png')
mogrify -depth 8 $(find -iname '*.PNG')
</pre>

### Running tests
Tests use NUnit under Mono.

## Download prebuilt package

* openSUSE: http://software.opensuse.org/package/GitExtensions
  * which is currently fed by https://build.opensuse.org/package/show/home:codeminister/GitExtensions.

## macOS/Mono
macOS Mono support for Git Extensions is unknown.

Note specifically though that you at least in 5.4 must run tMono in 32bit version as the 64bit WinForm support is incomplete. Start with --arch=32.
http://www.mono-project.com/docs/about-mono/supported-platforms/osx/
