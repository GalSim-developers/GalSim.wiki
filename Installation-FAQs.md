TODO: Build up better questions, and better answers, over time...

## How do I "make clean" using scons?
Type **scons -c** at prompt.

## Scons is not finding some of my include files for the various libraries.  What can I do about that?  (From Issue #16)

The specific issue that Joerg was having with RHEL cfitsio is now fixed, but this might come up again in other situations.

The general solution if SCons isn't finding a header file or an include file is to tell SCons about extra locations to look with the SCons parameters EXTRA_INCLUDE_PATH or EXTRA_LIB_PATH.  e.g.

**scons EXTRA_INCLUDE_PATH=/usr/include/cfitsio**

Ultimately we will want to fix these issues by changing where scons looks by default, but if you have a non-standard installation of something, these flags may be necessary.

## SCons says I can't build against Boost.Python. What might be wrong?

Once you have installed Boost, you can check that it links to the version of python that will be used for GalSim and on which you have installed Numpy and Pyfits by typing

  **ldd** _BOOST_LIBDIR_**/libboost_python**_POSSIBLE_SUFFIX_**.so** (on Linux)

  **otool -L**_BOOST_LIBDIR_**/libboost_python**_POSSIBLE_SUFFIX_**.dylib** (on OSX)

If the Python library listed is the one you will be using, all is well. If not, Boost can be forced to use a different version by specifying the following options to the ./bootstrap.sh installation script (defaults in [] brackets):

  **--with-python=**_PYTHON_ specify the Python executable [python]

  **--with-python-root=**_DIR_ specify the root of the Python installation  [automatically detected, but some users have found they have to force it to use a specific one because it detected the wrong one]

## In Mac OSX, can I use fink to handle all my GalSim library dependencies?
TODO: Say something.

## Scons seems to be retaining variables specified at the command line inappropriately.  How do I get it to forget previous options?  (From Issue #22)

This is actually a feature, not a bug, so let me explain.

SCons will retain any flags that you specify on the command line until you change them to something else. This is usually helpful, since once you get the correct BOOST_DIR, TMV_DIR, etc. working, you don't want to have to specify them every time you recompile the code. That includes EXTRA_FLAGS as well. So if you want to remove the EXTRA_FLAGS option that was previously set, you should run with EXTRA_FLAGS="".

All the currently active (non-default) parameters are listed in the file gs_scons.conf. You can even edit them directly there if you want, which is sometimes easier. Especially if you just want to remove a parameter, it can be quicker to open the file, delete that line, and then type scons. Or if you need to edit a directory entry, it can be easier to edit it in the conf file, rather than retype the whole thing correctly.