# Installation

### Dependencies 
LibRAG needs the following packages to be installed in order to be compiled.

* Boost libraries
* LibXML2
* CMake
* g++ compiler

### Build
To build LibRAG, go to the _build_ directory (create it if it does not exist yet), open a terminal and enter the following lines:

`cmake -DCMAKE_BUILD_TYPE=Release -DINSTALL_PATH_INCLUDE=<path to include files> -DINSTALL_PATH_LIB=<path to .so or.dylib file> ..`

Set the variables `INSTALL_PATH_INCLUDE` and `INSTALL_PATH_LIB` respectively to the path you want to install the include files and the library binary to.

If some dependencies can't be found, CMake will display an error message. Install the missing packages, then repeat the previous command. Next, compile the library using the `make` command.

Install the library to the paths you set using the command `make install`.



