## Overview

The basic configuration method is to use a dictionary which can be parsed in python.  Within that structure, each field can either be a value, another dictionary which is then further parsed, or occasionally a list of items (which can be either values or dictionaries).  The hierarchy can go as deep as necessary. 

Our example config files are all yaml files, which get read using the executable galsim_yaml.  (TODO: Get this installed into PREFIX/bin so it's in the user's path.)  This is a nice format for config files, but it's not required.  Anything that can represent a dictionary will do.  (TODO: For example, we also provide an executable galsim_json, which reads in and processes json-style config files.)

If you would like a kind of tutorial that goes through typical uses of the config files, there are example config files in the examples directory.  See [Tutorials](https://github.com/GalSim-developers/GalSim/wiki/Tutorials) for more information.

Not everything that is described in this documentation is currently enabled in the code.  Any item that is marked "TODO" is not currently working the way we want.  If you'd really like one of these features to be added, please let us know.  This will help us prioritize work.  We'll (probably) get to everything eventually, but we'd rather work on things that users actually want.  :)

## The top level fields

At the top level, there are 5 basic fields:
* psf defines what kind of PSF profile to use.
* gal defines what kind of galaxy profile to use.
* image defines some extra information about the images to draw for each object.
* input defines any necessary input files.
* output defines the output files.

None of these are technically required, although it is an error to have _neither_ psf nor gal.  (You need to draw something!)  But the most common usage would be to use at least psf, gal, image and output.  (It's not uncommon for there to be no input files, so you'll often omit the input field.)

We'll go through each one in turn.  As we do, some values will be called float_value, int_value, etc.  These can either be a value directly (e.g. float_value could just be 1.5), or they can be a dict that describes how the value should be generated each time (e.g. a random number or read in from an input catalog).  We defer the descriptions of those to the next section "Setting values" that explains how you can specify each kind of value.

In addition each final level field will have either (required) or (default = something) to indicate whether the item is required or if there is some sensible default value.

### psf

### gal

### image

The image field defines some information about how to draw the image _of each object_.  The information about how to assemble these independent postage stamps into a larger image (if desired) is specified by output.image_type

The value image fields are:
* **size = int_value (default = 0)**  If you want square images for each objects (common), you just need to set this one value and the images will be size x size.  The default = 0 means that GalSim should automatically determine a good size for the image that will encompass most of the flux of the object.
* **xsize = int_value (default = size)**  If you want non-square images, you can specify xsize and ysize separately instead.  It is an error for only one of them to be non-zero.
* **ysize = int_value (default = size)**
* **pixel_scale = float_value (default = 1.0)**  The pixel scale in arcsec.  Most size parameters for the profiles are taken to be specified in arcsec.  If you would rather specify everything in pixels, just leave off the pixel_scale (or set it to 1.0) and then 1 pixel = 1 arcsec, so everything should work the way you expect.
* **random_seed = int_value (default = 0)**  The initial random seed value to use for the first object.  Each successive object gets the next integer value in sequence.  We do it this way rather than just continue the random numbers from the random number generator so that the output is deterministic even when using multiple processes to build each image.  The default = 0 means to use the time as the initial seed.
* **draw_method = str_value (default = 'fft')**  Either 'fft' or 'phot'.  'fft' means to use fast fourier transforms to calculate the convolution of the psf, the pixel and the galaxy to draw on the image.  (Technically, for some profiles, GalSim will choose to use real_space convolutions when that is expected to be faster and/or more accurate.)  phot means to use photon shooting instead, which may be faster for low S/N objects.
* **noise = dict**  Specify the kind of noise you want added to the image.
    * **type = str_value (required)**  Valid options are 'Gaussian', 'Poisson', 'CCDNoise'.
    * Gaussian options
        * **sigma = float_value (either sigma or variance is required)**  The rms of the noise in ADU.
        * **variance = float_value (either sigma or variance is required)**  The variance of the noise in ADU^2.
    * Poisson options
        * **sky_level = float_value (required)**  The sky level in ADU/arcsec^2 to use for the noise.  Note: this doesn't add this level as a background level to the image.  It just adds noise consistent with there having been this level of sky before sky subtraction.  (TODO: Add an option to have a background sky level in the final image.)
    * CCDNoise options
        * **sky_level = float_value (required)**  The sky level in ADU/arcsec^2 to use for the noise.
        * **gain = float_value (default = 1.0)**  The CCD gain in e-/ADU.
        * **read_noise = float_value (default = 0.0)**  The CCD read noise in ADU.
* **wcs = dict**  Specify a WCS shear to apply to the image.  (TODO: Not sure if this is implemented correctly.  Need to verify accuracy.)  (TODO: Should add in more WCS types than just a simple shear.)
    * **shear = shear_value (required)**  The shear to apply.

### input

There are currently two valid input fields:
* catalog defines an input catalog that has values for each object.
* real_catalog defines a catalog of real galaxy images.

They expect the following sub-fields:

* catalog
** file_name = str_value (required)  Filename of the input catalog.
** dir = str_value (default = '.')  Directory catalog is in.
** file_type = str_value (default = determine from extension or, if that fails, 'ASCII')  Either 'ASCII' or (TODO) 'FITS'.
** comments = str_value (default = '#') The character used to indicate the start of a comment in an ASCII catalog.

* real_catalog  (TODO: cf. Issue #168.  Might want this functionality to change after that issue gets more settled.  e.g. multiple files?  preload default = True?)
** file_name = str_value (required)  Filename of the input catalog.
** dir = str_value (default = '.')  Directory catalog is in.
** preload = bool_value (default = False)  Whether to preload all the head information into memory at the start rather than read the fits file each time when requested.  

### output

## Setting values

### float_value

### int_value

### bool_value

### str_value

### shear_value

### angle_value
