Welcome to the gem5 wiki!

Prerequisite:

`sudo apt-get install scons`

protobuf version 2.X, doesn't support version 3, you might need to build it from source:
https://github.com/google/protobuf/releases/tag/v2.6.1

`sudo apt-get install protobuf-compiler libprotobuf-dev libgoogle-perftools-dev`


Building (for x86):

`scons build/x86/gem5.opt`

For different version of gcc/g++:

`export LD_LIBRARY_PATH=<protoc_dir>`

`CC=gcc-4.8 CXX=g++-4.8 scons -j <num_jobs> build/x86/gem5.opt`


