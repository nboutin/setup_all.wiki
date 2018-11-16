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
## Plugin
* Bash Editor
* CMake Editor
# Git
`sudo apt install git`

# CMake
```
sudo apt install cmake

cmake -H. -Bbuild
cmake --build build
cmake --build build --target test
```