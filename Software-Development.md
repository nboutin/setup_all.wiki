# Eclipse
## Download
https://eclipse.org/downloads/<br>
`tar xvfz  eclipse-inst-linux64.tar.gz`
## Installation
```
sudo apt install openjdk-8-jre icedtea-8-plugin
./eclipse-inst
```
## Setup
### Clean toolbar
* Window->Perspective->Customize Perspective..
* Disable/Enable useless/useful items
### General configuration
Limit number of opened tabulations:
> General->Editors->Number of opened editors before closing: 6

Use Doxygen syntax coloring for C++ comments:
> C/C++->Editor->Workspace default: Doxygen
### Clang-format
Install Eclipse plugin CppStyle

## Plugin
* Bash Editor
* CMake Editor
* CppStyle
# Git
>sudo apt install git

# Clang-format
>sudo apt install clang-format-6.0

# CMake
```
sudo apt install cmake

cmake -H. -Bbuild
cmake --build build
cmake --build build --target test
```