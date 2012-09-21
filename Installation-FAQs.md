## How do I "make clean" using scons?
Type `scons -c` at prompt.

## Scons is not finding some of my include files for the various libraries.  What can I do about that?  (From Issue #16)

The specific issue that Joerg was having with RHEL cfitsio is now fixed, but this might come up again in other situations.

The general solution if SCons isn't finding a header file or an include file is to tell SCons about extra locations to look with the SCons parameters `EXTRA_INCLUDE_PATH` or `EXTRA_LIB_PATH`.  e.g.

    scons EXTRA_INCLUDE_PATH=/usr/include/cfitsio

Ultimately we will want to fix these issues by changing where scons looks by default, but if you have a non-standard installation of something, these flags may be necessary.

## SCons ignores FFTW_DIR setting, even though the directory has been correctly specified.

If you have two versions of FFTW installed in two directories, both of which SCons have been assigned to search, then if SCons finds the incompatible-with-the-rest version in the first directory, it will complain that it can't find it and exit, even if the correct version is in the second directory. Typically, the FFTW version will be incompatible if it was compiled with a different compiler than the one SCons is using.

The solutions are (1) remove the irrelevant version, or (2) re-install the irrelevant version in a directory that SCons does not see.  Another option is to (3) use a compiler compatible with the FFTW that SCons finds.

## SCons says I can't build against Boost.Python. What might be wrong?

### Was Boost.Python built against the "wrong" version of Python?
Once you have installed Boost, you can check that it links to the version of python that will be used for GalSim and on which you have installed Numpy and Pyfits by typing

  `ldd <BOOST_LIBDIR>/libboost_python<POSSIBLE_SUFFIX>.so` (on Linux)

  `otool -L<BOOST_LIBDIR>/libboost_python<POSSIBLE_SUFFIX>.dylib` (on OSX)

If the Python library listed is the one you will be using, all is well. If not, Boost can be forced to use a different version by specifying the following options to the ./bootstrap.sh installation script (defaults in [] brackets):

  `--with-python=<PYTHON>` specify the Python executable [python]

  `--with-python-root=<DIR>` specify the root of the Python installation  [automatically detected, but some users have found they have to force it to use a specific one because it detected the wrong one]

### Have I installed Boost.Python in a non-standard (non-system) location?
If you have

1. Installed Boost.Python into a non-standard location, e.g. somewhere in your home directory.  This may be done to avoid requiring root/admin access to write into the normal locations such as `/usr/local`. And...

2. Are getting build error messages something like (Linux):
```
.sconf_temp/conftest_10: error while loading shared libraries: libboost_python.so.1.49.0: cannot open shared object file: No such file or directory
Checking if we can build against Boost.Python... no
Cannot run program built with Boost.Python.
```
or (Mac OSX):
```
dyld: Library not loaded: libboost_python.dylib
Referenced from:
/Users/Rick/Desktop/GalSim-developers-GalSim-651eca4/.sconf_temp/conftest_10
Reason: image not found
sh: line 1: 41400 Trace/BPT trap: 5 .sconf_temp/conftest_10 >
".sconf_temp/conftest_10.out"
Checking if we can build against Boost.Python... no
Cannot run program built with Boost.Python.
```
...then you may simply be suffering from a library linking issue that can be solved (as a temporary, stopgap measure) by adding the Boost.Python library location to the environment variable `LD_LIBRARY_PATH` (Linux) or `DYLD_LIBRARY_PATH` (Mac OSX).  See the following link for some details in Linux: http://tldp.org/HOWTO/Program-Library-HOWTO/shared-libraries.html (Section 3.5); and the following link for some details in Mac OSX: https://developer.apple.com/library/mac/#documentation/Darwin/Reference/Manpages/man1/dyld.1.html.

## In Mac OSX, can I use fink to handle all my GalSim library dependencies?
Almost.  You need to install pyfits and numpy from source, but those are pretty simple (Just "python setup.py install" for each of them.)

For the rest, here are the appropriate fink commands to use:

    fink install scons
    fink install fftw3
    fink install tmv0
    fink install boost1.46.1.cmake

## Scons seems to be retaining variables specified at the command line inappropriately.  How do I get it to forget previous options?  (From Issue #22)

This is actually a feature, not a bug, so let me explain.

SCons will retain any flags that you specify on the command line until you change them to something else. This is usually helpful, since once you get the correct BOOST_DIR, TMV_DIR, etc. working, you don't want to have to specify them every time you recompile the code. That includes EXTRA_FLAGS as well. So if you want to remove the EXTRA_FLAGS option that was previously set, you should run with EXTRA_FLAGS="".

All the currently active (non-default) parameters are listed in the file gs_scons.conf. You can even edit them directly there if you want, which is sometimes easier. Especially if you just want to remove a parameter, it can be quicker to open the file, delete that line, and then type scons. Or if you need to edit a directory entry, it can be easier to edit it in the conf file, rather than retype the whole thing correctly.

## I'm getting some error about a "bad value" and "recompile with -fPIC".  What's the problem? (from Issue #132)

Python loads all of its libraries at run time, which means that all the libraries need to be shared libraries, rather than the static libraries that you might be used to.  Usually, this isn't a problem as most distributions include shared libraries by default.  However, occasionally one might come only as a static library.  

It's still possible that this is ok if it was compiled with "position independent code" (PIC).  It just means that we need to explicitly include the objects in the static library in with our GalSim library so that it can be loaded at runtime by python.  So the builder tries to do that.  

However, if the static library wasn't compiled with the "-fPIC" flag, then this will fail with a message something like the following:
```
/usr/bin/ld: /usr/local/lib/libfftw3.a(mapflags.o): relocation R_X86_64_32 against `.rodata' can not be 
used when making a shared object; recompile with -fPIC
/usr/local/lib/libfftw3.a: could not read symbols: Bad value
collect2: ld returned 1 exit status
scons: *** [lib/libgalsim.so.0] Error 1
```

If you get a message similar to this, then it means that you need to re-install the library in question.  In the above example it is the fftw3 library.  You need to re-install the library with whatever options are necessary to get it to build a shared library rather than a static library.

## I have TMV installed, but scons fails, and in the config.log file I see lines about library files not matching the architecture being linked.

Issue #203 is an example of this.  Some of the lines in the config.log file were:
```
ld: warning: in /sw/lib/libtmv_symband.dylib, file was built for i386 which is not the architecture being linked (x86_64)
ld: warning: in /sw/lib/libfftw3.dylib, file was built for i386 which is not the architecture being linked (x86_64)
ld: warning: in /sw/lib/libtmv.dylib, file was built for i386 which is not the architecture being linked (x86_64)
```

The problem here is that some systems intermix 32 bit and 64 bit libraries.  In this case, it was a Mac running Snow Leopard, but there may be other systems with similar issues.  The TMV libraries installed by fink were installed as 32 bit libraries.  But for GalSim, g++ was building 64 bit binaries.  Since they didn't match, g++ ignores the discrepant libraries and then gets linking errors.

In this case, the recommendation was to switch fink to 64-bit.  This is usually what you want, even though the default installation for Snow Leopard is 32-bit.  You can do this either as two separate fink setups (typically installed in /sw and /sw64), or just overwriting the current 32-bit version with a new 64-bit installation.  See [here](http://macimproved.wordpress.com/2010/02/01/64-bit-apple/) for more information.

If you are seeing this kind of error and you're not using fink, you just need to find some way to install the library with the right bit-ness.  Usually, this would just involve re-installing the problematic library and make sure you use the same compiler that you are using for GalSim.  This should usually do the trick.

## Scons ends with "Cannot run program built with NumPy."  Why not?  I can "import numpy" just fine from python.

This could be because python was not configured to make the shared libraries required for using python with C (or C++) programs.  Look at the end of the file config.log.  It probably ends with something like:

    .sconf_temp/conftest_7 > .sconf_temp/conftest_7.out
    scons: Configure: no

Then try running this program (.sconf_temp/conftest_7 above) and see why it fails.  If the output is:

    ImportError: numpy.core.multiarray failed to import

then this is likely the problem.  You need to recompile python starting at the configure step, and make sure to use the "--enable-shared" flag for the configure command.  This should make the required libraries.

This seems to only be a problem for versions of python built from source.  Most of the distro versions seem to include the shared libraries.

## I'm getting lots of warnings with "ld: warning: could not create compact unwind for..."  Can I get rid of them?

This seems to be a Mac problem with the linker on some Macs.  The solution is to use:

    scons EXTRA_FLAGS='-Wl,-no_compact_unwind'

