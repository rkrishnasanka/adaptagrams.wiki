Ubuntu Installation Instructions

Basically if we want to use the autogen.sh in the cola we need to have GCC 4.9. For whatever reason none of the other GCC versions work. 

Also do not change the default autogen.sh even if you want to use the SWIG interface

This fails some tests towards the end but it doesn't seem to matter at the moment.

For the WIG python interface, we need to remove the std-lib options in the given file. I also modified the python and make file to use python3

