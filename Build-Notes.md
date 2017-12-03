Welcome to the gem5 wiki!

Prerequisite:

`sudo apt-get install scons`

`sudo apt-get install protobuf-compiler libprotobuf-dev libgoogle-perftools-dev`

Protobuf version 2.X, doesn't support version 3, you might need to build it from source if your gcc is 5.0+.

https://github.com/google/protobuf/releases/tag/v2.6.1
If you install it in /usr/local/ (on Ubuntu 14.04+ at least) it will mess up with current installation. Better idea to install it somewhere else /opt/protobuf/ just for gem5 compilation and add it during compile:

then to compile gem5 do this:
`export LD_LIBRARY_PATH=/opt/protobuf/`
`export LIBRARY_PATH=/opt/protobuf/lib/`

and when running 
`export LD_LIBRARY_PATH=/opt/protobuf/lib/`


Building (for x86):

`scons build/x86/gem5.opt`

For different version of gcc/g++:

`CC=gcc-4.8 CXX=g++-4.8 scons -j <num_jobs> build/x86/gem5.opt`


