# Installation

### Dependencies 
LibRAG needs the following packages to be installed in order to be compiled.

* Boost libraries
* LibXML2
* CMake
* g++ compiler

### Build
To build LibRAG, go to the _build_ directory, open a terminal and enter the following lines:

`cmake -DCMAKE_BUILD_TYPE=Release ..`

If some dependencies can't be found, CMake will display an error message. Install the missing packages, then repeat the previous command. Next, compile the library using the `make` command.



