# Windows - Visual Studio 2017
## Prerequisites
* MS Visual Studio 2017
* Microsoft Visual C++ 2013 Update 1 (the free Express edition will work)
* If you have multiple MSVS installation use MSVS Developer console from target version.
* This build is for 64bit binaries.
## Set up the directory structure
* Create a base directory for all projects. I'm putting everything in D:\projects\tusc, you can use whatever you like. In several of the batch files and makefiles, this directory will be referred to as GRA_ROOT:
`mkdir D:\projects\tusc`
* Clone the TUSC Core repository
```
D:
cd D:\projects\tusc
git clone https://github.com/TUSCNetwork/tusc-core.git
cd tusc-core
git submodule update --init --recursive
```
* Ensure ml64.exe is in your path
  
  Mine is located here but yours may vary `C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\bin\amd64`

* Download Perl

  Download and install the most current version of Padre. It will install Perl and add it to your path.

  http://padre.perlide.org/download.html

  Restart your machine.

* Download CMake

  Download the latest Win32 Zip build CMake from 
  http://cmake.org/cmake/resources/software.html (version 3.13.1 as of 
  this writing). Unzip it to your base directory, which will create a 
  directory that looks something like D:\projects\tusc\cmake-3.13.1-win64-x64. Rename this directory to 
  D:\projects\tusc\CMake.

  If you already have CMake installed elsewhere on your system you can 
  use it, but TUSC Core has a few batch files that expect it to be in 
  the base directory's CMake subdirectory, so those scripts would need 
  tweaking.

  Ensure the new CMake's bin directory is in your path: `D:\Projects\TUSC\CMake\bin`
* Boost

  TUSC Core depends on the Boost libraries version 1.57 ~ 1.65. You can 
  build them from source.

  * download boost source from http://www.boost.org/users/download/
    * For the sake of guaranteed compilation, please use boost_1_65_0
  * unzip it to the base directory D:\projects\tusc.
  * This will create a directory like D:\projects\tusc\boost_1_65_0.

* OpenSSL

  TUSC Core depends on OpenSSL version 1.0.1 or 1.0.2, and you must 
  build this from source.

  * download OpenSSL source from http://www.openssl.org/source/
    * For the sake of guaranteed compilation, please use openssl-1.0.2p
  * Untar it to the base directory D:\projects\tusc

* this will create a directory like D:\projects\tusc\openssl-1.0.2p.
* At the end of this, your base directory should look like this (directory names will be slightly different for the 64bit versions):

```
D:\projects\tusc
+- projects\tusc\tusc-core
+- boost_1_65_0
+- CMake
+- openssl-1.0.2p
```

## Build the library dependencies
* Set up environment for building:
```
D:
cd D:\projects\tusc
notepad setenv_x64.bat
```

Put this into the notepad window, then save and quit.

```
@echo off
set GRA_ROOT=d:\projects\tusc
set OPENSSL_ROOT=%GRA_ROOT%\openssl-1.0.2p
set OPENSSL_ROOT_DIR=%OPENSSL_ROOT%
set OPENSSL_INCLUDE_DIR=%OPENSSL_ROOT%\include
set BOOST_ROOT=%GRA_ROOT%\boost_1_65_0

set PATH=%GRA_ROOT%\CMake\bin;%BOOST_ROOT%\lib;%PATH%

echo Setting up VS2017 environment...
call "%VS140COMNTOOLS%\..\..\VC\vcvarsall.bat" x86_amd64
```

Then run

`setenv_x64.bat`

* Build OpenSSL DLLs

```
D:
cd D:\projects\tusc\openssl-1.0.2p
perl Configure VC-WIN64A --prefix=D:\projects\tusc\OpenSSL
ms\do_win64a.bat
nmake -f ms\ntdll.mak
nmake -f ms\ntdll.mak install
```

This will create the directory D:\projects\tusc\OpenSSL with the libraries, DLLs, and header files.

* Build Boost

```
D:
cd D:\projects\tusc\boost_1_65_0
bootstrap
.\b2.exe address-model=64
```

## Build project files for TUSC Core
* Run CMake:

```
D:
cd D:\projects\tusc\tusc-core
notepad run_cmake_x64.bat
```

Put this into the notepad window, then save and quit.

```
setlocal
call "d:\projects\tusc\setenv_x64.bat"
cd %GRA_ROOT%
cmake-gui -G "Visual Studio 12"
```

Then run

`run_cmake_x64.bat`

This pops up the cmake gui, but if you've used CMake before it will probably be showing the wrong data, so fix that:

* Where is the source code: D:\projects\tusc\tusc-core
* Where to build the binaries: D:\projects\tusc\x64
Then hit **Configure**. It may ask you to specify a generator for this project; if it does, choose **Visual Studio 12 2013 Win64** for 64 bit builds and select **Use default native compilers**. Look through the output and fix any errors. Then hit **Generate**.

* Launch Visual Studio and load `D:\projects\tusc\x64\TUSC.sln`

* Set Active Configuration to `RelWithDebInfo`, ensure Active Solution platform is `x64 `for 64 bit builds

* _Build Solution_

Or you can build the `INSTALL `target in Visual Studio which will copy all of the necessary files into your `D:\projects\tusc\install` directory, then copy all of those files to the `bin `directory.