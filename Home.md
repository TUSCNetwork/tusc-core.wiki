Building
TUSC requires a 64-bit operating system to build

TUSC requires a Boost version in the range [1.57, 1.65.1]. Versions earlier than 1.57 or newer than 1.65.1 are NOT supported. If your system Boost version is newer, then you will need to manually build an older version of Boost and specify it to CMake using -DBOOST_ROOT:

cmake -DBOOST_ROOT=~/boost160 .

* [Windows](https://github.com/TUSCNetwork/tusc-core/wiki/BUILD_WIN32)