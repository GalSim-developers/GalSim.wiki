This page covers questions about installing GalSim with pip or setup.py.  For questions about installing with SCons, go [here](https://github.com/GalSim-developers/GalSim/wiki/Installation-FAQ-(SCons)).

Sorry this page is so spare currently.  This is a new installation process, so we're not sure yet what the "frequently-asked" questions will be.  For now, see the installation instructions [here](https://github.com/GalSim-developers/GalSim/blob/noboost/INSTALL.md)

1. Dependencies

2. Installing with pip

    - [`Installation requires setuptools version >= 38.`](#instalation-requires-setuptools-version--38)

    - [`[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed`](#ssl-certificate_verify_failed-certificate-verify-failed)


3. Installing with setup.py

4. Installing with conda

5. Importing galsim after installation
    - [`ImportError: cannot import name '_galsim'`](#importerror-cannot-import-name-_galsim)

    - [`ImportError: [...]/site-packages/galsim/_galsim.so: undefined symbol`](#importerror-site-packagesgalsim_galsimso-undefined-symbol)
----
----

## 1. Dependencies

----
## 2. Installing with pip

#### `Installation requires setuptools version >= 38.`

When running `pip install galsim`, you may get the message:

```
    ****
        Installation requires setuptools version >= 38.
        Please upgrade or install with pip install -U setuptools
    ****
    
    Traceback (most recent call last):
      File "<string>", line 1, in <module>
      File "/private/tmp/pip-build-a04km4cq/galsim/setup.py", line 30, in <module>
        from setuptools.command.build_clib import build_clib
    ImportError: No module named 'setuptools.command.build_clib'
```

The suggestion to run `pip install -U setuptools` is normally effective to get this working.

#### `[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed`

Sometimes you may run into an SSL certificate verify error.  E.g. the following output:

```
Collecting galsim
  Downloading https://files.pythonhosted.org/packages/f5/c9/eae469e73476b208701a7cb21a22daec61ec16cfb121e1abb328a9344e9f/GalSim-2.0.0rc1.tar.gz (36.4MB)
    100% |████████████████████████████████| 36.4MB 33kB/s 
    Complete output from command python setup.py egg_info:
    Download error on https://pypi.org/simple/eigency/: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed (_ssl.c:600) -- Some packages may not be found!
    Couldn't find index page for 'eigency' (maybe misspelled?)
    Download error on https://pypi.org/simple/: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed (_ssl.c:600) -- Some packages may not be found!
    No local packages or working download links found for eigency>=1.77
    Traceback (most recent call last):
      File "<string>", line 1, in <module>
      File "/private/tmp/pip-build-7cpz0c4h/galsim/setup.py", line 864, in <module>
        zip_safe=False,
      File "/sw/lib/python3.4/site-packages/setuptools/__init__.py", line 128, in setup
        _install_setup_requires(attrs)
      File "/sw/lib/python3.4/site-packages/setuptools/__init__.py", line 123, in _install_setup_requires
        dist.fetch_build_eggs(dist.setup_requires)
      File "/sw/lib/python3.4/site-packages/setuptools/dist.py", line 514, in fetch_build_eggs
        replace_conflicting=True,
      File "/sw/lib/python3.4/site-packages/pkg_resources/__init__.py", line 770, in resolve
        replace_conflicting=replace_conflicting
      File "/sw/lib/python3.4/site-packages/pkg_resources/__init__.py", line 1053, in best_match
        return self.obtain(req, installer)
      File "/sw/lib/python3.4/site-packages/pkg_resources/__init__.py", line 1065, in obtain
        return installer(requirement)
      File "/sw/lib/python3.4/site-packages/setuptools/dist.py", line 581, in fetch_build_egg
        return cmd.easy_install(req)
      File "/sw/lib/python3.4/site-packages/setuptools/command/easy_install.py", line 667, in easy_install
        raise DistutilsError(msg)
    distutils.errors.DistutilsError: Could not find suitable distribution for Requirement.parse('eigency>=1.77')
    Using setuptools version 39.2.0
    Python version =  3.4.3 (default, Sep 26 2015, 00:09:24)
    [GCC 4.2.1 Compatible Apple LLVM 6.0 (clang-600.0.57)]
    Adding eigency to build_dep
    GalSim version is 2.0.0rc1
```

The result is that pip cannot automatically install the dependencies for you.  So the solution is to just install each one by hand.  In the above case, just `pip install -U eigency`.  Then, in my case, that also failed to find *its* dependency, setuptools_scm.  So I had to do `pip install -U setuptools_scm`.  Etc.

There may be a different solution to fix the underlying problem with the SSL certificate, but manual installation of the dependencies worked, so I didn't investigate further.

----
## 3. Installing with setup.py

----
## 4. Installing with conda

----
## 5. Importing galsim after installation

#### `ImportError: cannot import name '_galsim'`

a) This error can happen if you try to `import galsim` in the GalSim repository directory.  Python tries to import the `galsim` directory that it finds there, rather than the (correct) installed one.  Try changing to a different directory and running Python from there.

b) Sometimes you can end up with multiple GalSim versions installed on your machine, and python can get confused about which one is the right one to use.  Especially if you have switched among the pip, SCons, and setup.py installation methods.  Try deleting any old versions of GalSim on your system and trying again.

Note: If you aren't sure which GalSim installation python is trying to import, you can use the `imp` module.  `imp.find_module('galsim')` returns a tuple whose second element is the directory location of `galsim` that `import galsim` will try to import.

#### `ImportError: [...]/site-packages/galsim/_galsim.so: undefined symbol`

a) This probably means that the `_galsim.so` file that is installed is not the current version, and a clean installation will likely fix the problem.

E.g. Niall MacCrann reported the following error:
```
>> import galsim
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/global/project/projectdirs/des/maccrann/py3/lib/python3.6/site-packages/galsim/__init__.py", line 94, in <module>
    from .position import PositionI, PositionD
  File "/global/project/projectdirs/des/maccrann/py3/lib/python3.6/site-packages/galsim/position.py", line 22, in <module>
    from . import _galsim
ImportError: /global/project/projectdirs/des/maccrann/py3/lib/python3.6/site-packages/galsim/_galsim.so: undefined symbol: _ZN6galsim7Silicon10accumulateIfEEdRKNS_11PhotonArrayENS_14UniformDeviateENS_9ImageViewIT_EENS_8PositionIiEE
```
He found that deleting the files in this directory and doing a clean install fixed it.

Sometimes, especially when switching from a SCons-based installation to a pip or setup.py installation, not all of the previous version's files are correctly removed or updated, so manual deleting may be required.  Further updates should work fine if you keep using the same installation method.
