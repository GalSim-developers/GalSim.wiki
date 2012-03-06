TODO: Build up better questions, and better answers, over time...

### How do I "make clean" using scons?
Type **scons -c** at prompt.

### Scons is not finding some of my include files for the various libraries.  What can I do about that?

This is a known issue for RHEL citsio, but could conceivably come up in other circumstances.  For now, per Mike's response to issue #16, you can put an extra argument for scons, e.g. 

**scons EXTRA_INCLUDE_PATH=/usr/include/cfitsio**

Ultimately we will want to fix these issues by changing where scons looks, but this is the quick fix for now.

### I can't build against Boost.Python, what might be wrong?

Once you have installed Boost, you can check that it links to the version of python that will be used for GalSim and on which you have installed Numpy and Pyfits by typing

  **ldd** $YOUR_BOOST_LIB_LOCATION**/libboost_python**_POSSIBLE_SUFFIX_**.so** (on Linux)

  **otool -L**$YOUR_BOOST_LIB_LOCATION**/libboost_python**_POSSIBLE_SUFFIX_**.dylib** (on OSX)

If the Python library listed is the one you will be using, all is well. If not, Boost can be forced to use a different version by specifying the following options to the ./bootstrap.sh installation script (defaults in [] brackets):

  **--with-python=**_PYTHON_ specify the Python executable [python]

  **--with-python-root=**_DIR_ specify the root of the Python installation  [automatically detected, but some users have found they have to force it to use a specific one because it detected the wrong one]

### In Mac OSX, can I use fink to handle all my GalSim library dependencies?
TODO: Say something.