## Overview

The basic configuration method is to use a dictionary which can be parsed in python.  Within that structure, each field can either be a value, another dictionary which is then further parsed, or occasionally a list of items (which can be either values or dictionaries).  The hierarchy can go as deep as necessary. 

Our example config files are all yaml files, which get read using the executable galsim_yaml.  (TODO: Get this installed into PREFIX/bin so it's in the user's path)  This is a nice format for config files, but it's not required.  Anything that can represent a dictionary will do.  (TODO: For example, we also provide an executable galsim_json, which reads in and processes json-style config files.)

If you would like a kind of tutorial that goes through typical uses of the config files, there are example config files in the examples directory.  See [Tutorials](https://github.com/GalSim-developers/GalSim/wiki/Tutorials) for more information.

At the top level, there are 5 basic fields:
* psf defines what kind of PSF profile to use.
* gal defines what kind of galaxy profile to use.
* image defines some extra information about the images to draw for each object.
* input defines any necessary input files.
* output defines the output files.

None of these are technically required, although it is an error to have _neither_ psf nor gal.  (You need to draw something!)  But the most common usage would be to use at least psf, gal, image and output.  (It's not uncommon for there to be no input files, so you'll often omit the input field.)

## The psf field

## The gal field

## The image field

## The input field

## The output field

## Ways to set a float_value

## Ways to set an angle_value

## Ways to set an int_value

## Ways to set a str_value