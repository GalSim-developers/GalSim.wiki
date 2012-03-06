TODO: Build up better questions, and better answers, over time...

### I can't build against Boost.Python, what might be wrong?
TODO: Say something, base on info in INSTALL

### In Mac OSX, can I use fink to handle all my GalSim library dependencies?
TODO: Say something.

### How do I "make clean" using scons?
Type **scons -c** at prompt.

### Scons is not finding some of my include files for the various libraries.  What can I do about that?

This is a known issue for RHEL citsio, but could conceivably come up in other circumstances.  For now, per Mike's response to issue #16, you can put an extra argument for scons, e.g. 

scons EXTRA_INCLUDE_PATH=/usr/include/cfitsio

Ultimately we will want to fix these issues by changing where scons looks, but this is the quick fix for now.