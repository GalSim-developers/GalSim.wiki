## Overview

The basic configuration method is to use a dictionary which can be parsed in python.  Within that structure, each field can either be a value, another dictionary which is then further parsed, or occasionally a list of items (which can be either values or dictionaries).  The hierarchy can go as deep as necessary. 

Our example config files are all yaml files, which get read using the executable galsim_yaml.  (TODO: Get this installed into PREFIX/bin so it's in the user's path.)  This is a nice format for config files, but it's not required.  Anything that can represent a dictionary will do.  (TODO: For example, we also provide an executable galsim_json, which reads in and processes json-style config files.)

If you would like a kind of tutorial that goes through typical uses of the config files, there are example config files in the examples directory.  See [Tutorials](https://github.com/GalSim-developers/GalSim/wiki/Tutorials) for more information.

Not everything that is described in this documentation is currently enabled in the code.  Any item that is marked "TODO" is not currently working the way we want.  If you'd really like one of these features to be added, please let us know.  This will help us prioritize work.  We'll (probably) get to everything eventually, but we'd rather work on things that users actually want.  :)

## The top level fields

At the top level, there are 6 basic fields:
* psf defines what kind of PSF profile to use.
* gal defines what kind of galaxy profile to use.
* pix defines what kind of pixel profile to use.
* image defines some extra information about the images to draw for each object.
* input defines any necessary input files.
* output defines the output files.

None of these are technically required, although it is an error to have _neither_ psf nor gal.  (You need to draw something!)  But the most common usage would be to use at least psf, gal, image and output.  It's not uncommon for there to be no input files, so you'll often omit the input field.  And the default pix profile is normally what you want (a square pixel using the same pixel_scale that the drawn image will use), so you'll almost never want to bother with this one.

We'll go through each one in turn.  As we do, some values will be called float_value, int_value, etc.  These can either be a value directly (e.g. float_value could just be 1.5), or they can be a dict that describes how the value should be generated each time (e.g. a random number or read in from an input catalog).  We defer the descriptions of those to the next section "Setting values" that explains how you can specify each kind of value.

In addition each final level field will have either (required) or (default = something) to indicate whether the item is required or if there is some sensible default value.

### psf

The psf field defines the profile of the psf.  Technically, any profile can be used for either one.  Internally, we don't restrict which profiles are valid for psf and which are valid for gal.  However, most of the profiles are really more relevant for one or the other, so here we describe the types that are more likely to be used as a psf, and the others will be described in the gal section.

Valid psf fields are:
* **type** = str_value (required)  Valid options are:
    * 'Gaussian' which uses the following fields:
        * **sigma** = float_value (exactly one of sigma, fwhm or half_light_radius is required)
        * **fwhm** = float_value (exactly one of sigma, fwhm or half_light_radius is required)
        * **half_light_radius** = float_value (exactly one of sigma, fwhm or half_light_radius is required)
    * 'Moffat' which uses the following fields:
        * **beta** = float_value (required)
        * **scale_radius** = float_value (exactly one of scale_radius, fwhm or half_light_radius is required)
        * **fwhm** = float_value (exactly one of scale_radius, fwhm or half_light_radius is required)
        * **half_light_radius** = float_value (exactly one of scale_radius, fwhm or half_light_radius is required)
        * **trunc** = float_value (default=0)  The profile can be truncated to 0 at some radius if desired.  The default = 0 means no truncation.
    * 'Airy' which uses the following fields:
        * **lam_over_D** = float_value (required) (TODO: this is the only parameter name with a capital letter.  Change it to lam_over_d?  size?  rayleigh_size?  resolution?...)
        * **obscuration** = float_value (default = 0)
    * 'Kolmogorov' which uses the following fields:
        * **lam_over_r0** = float_value (exactly one of lam_over_r0, fwhm or half_light_radius is required)
        * **fwhm** = float_value (exactly one of lam_over_r0, fwhm or half_light_radius is required)
        * **half_light_radius** = float_value (exactly one of lam_over_r0, fwhm or half_light_radius is required)
    * 'AtmosphericPSF' is currently an older implementation of Kolmogorov, but we've kept the name because it will eventually be our class for modeling multiple-layer atmospheres (TODO).  For now, the valid options are:
        * **lam_over_r0** = float_value (either lam_over_r0 or fwhm is required)  Lambda / r0 where r0 is the Fried parameter.
        * **fwhm** = float_value (either lam_over_r0 or fwhm is required)
        * **oversampling** = float_value (default = 1.5)
    * 'OpticalPSF' which uses the following fields:
        * **lam_over_D** = float_value (required)
        * **defocus** = float_value (default = 0)
        * **astig1** = float_value (default = 0)
        * **astig2** = float_value (default = 0)
        * **coma1** = float_value (default = 0)
        * **coma2** = float_value (default = 0)
        * **spher** = float_value (default = 0)
        * **circular_pupil** = bool_value (default = True)
        * **obscuration** = float_value (default = 0)
        * **oversampling** = float_value (default = 1.5)
        * **pad_factor** = float_value (default = 1.5)
    * 'Sum' or 'Add' which uses the following field:
        * **items** = list (required)  A list of profiles to be added together.
    * 'Convolution' or 'Convolve' which uses the following field:
        * **items** = list (required)  A list of profiles to be convolved together.
    * 'List' which uses the following fields:
        * **items** = list (required)  A list of profiles to be convolved together.
        * **index** = int_value (default = Sequence from 0 to len(items)-1)
* **dilate** or **dilation** = float_value (default = 1.0)  Dilate the profile by a given scale, preserving the flux.
* **ellip** = shear_value (default = None)  Shear the profile by a given shear to give the PSF some non-round shape.

Note: There are more ways to modify a profile than the two I listed above (dilate and ellip).  Most of the other ways don't really apply to a PSF, but technically all the modifications described for gal below are also valid here.  

### gal

The gal field defines the profile of the psf.  As described above for the psf, any profile can be used for either psf or gal.  Here we describe the types that are more likely to be used as a galaxy profile.

Valid gal fields are:
* **type** = str_value (required)  Valid options are:
    * 'Gaussian' which uses the following fields:
        * **sigma** = float_value (exactly one of sigma, fwhm or half_light_radius is required)
        * **fwhm** = float_value (exactly one of sigma, fwhm or half_light_radius is required)
        * **half_light_radius** = float_value (exactly one of sigma, fwhm or half_light_radius is required)
    * 'Exponential' which uses the following fields:
        * **scale_radius** = float_value (exactly one of scale_radius, fwhm or half_light_radius is required)
        * **fwhm** = float_value (exactly one of scale_radius, fwhm or half_light_radius is required)
        * **half_light_radius** = float_value (exactly one of scale_radius, fwhm or half_light_radius is required)
    * 'Sersic' which uses the following fields:
        * **n** = float_value (required)  The Sersic index
        * **half_light_radius** = float_value (required)
    * 'DeVaucouleurs' which uses the following field:
        * **half_light_radius** = float_value (required)
    * 'RealGalaxy' This requires that input.real_catalog be specified.  It uses the following field:
        * **index** = int_value (required)  Which item in the catalog to use.  (TODO: add ID as another option?)  Special: If index is either a Sequence or Random and max is not specified, then max is automatically set to the number of items in the catalog - 1.
    * 'Sum' or 'Add' which uses the following field:
        * **items** = list (required)  A list of profiles to be added together.
    * 'Convolution' or 'Convolve' which uses the following field:
        * **items** = list (required)  A list of profiles to be convolved together.
    * 'List' which uses the following fields:
        * **items** = list (required)  A list of profiles to be convolved together.
        * **index** = int_value (default = Sequence from 0 to len(items)-1)
* **flux** = float_value (default = 1.0)  Set the flux of the galaxy in ADU.  Note that the component items in a Sum can also have fluxes specified, which can be used as fractional fluxes (e.g. 0.6 for the disk and 0.4 for the bulge).  Then the outer level profile can set the real flux for the whole thing.
* **dilate** or **dilation** = float_value (default = 1.0)  Dilate the profile by a given scale, preserving the flux.
* **ellip** = shear_value (default = None)  Shear the profile by a given shear to give the galaxy some non-round intrinsic shape.  (TODO: Does this currently preserve flux?  Do we want it to?)
* **rotate** or **rotation** = angle_value (default = 0)  Rotate the profile by a given angle.
* **magnify** or **magnification** = float_value (default = 1.0)  Magnify the profile by a given scale, preserving the surface brightness.
* **shear** = shear_value (default = None)  Shear the profile by a given shear.
* **shift** = shift_value (default = None)  Shift the centroid of the profile by a given amount relative to the center of the image on which it will be drawn.

Note: The modification items (dilate through shift) are done in the above order.  Some of these operations do not commute with each other, so the order is important.  The first few (dilate, ellip, rotate) are typically used to define the intrinsic shape of the galaxy.  The next two (magnify and shear) are typically used to define how the profile is modified by lensing.  The last one is used to provide variations in the sub-pixel position of the galaxy on the image.

### pix

The pix field defines the profile of the pixel.  However, you will almost never need to specify this one.  The default is to use the same pixel shape as the image uses, namely a square pixel whose size is image.pixel_scale.  However, if you want to model something a bit unusual like a slightly non-square pixel, or a non-uniform response across the pixel or something, then you might want to use this.  Of course, any profile type that is valid for psf or gal is technically allowed here as well.  But there is really only one that probably makes sense to use.

Valid pix fields are:
* **type** = str_value (required)  Valid options are:
    * 'Pixel' which uses the following fields:
        * **xw** = float_value (required)
        * **yw** = float_value (default = xw)
* All the other modifiers like **flux**, **ellip**, etc. that gal has are also valid here.

### image

The image field defines some information about how to draw the image _of each object_.  The information about how to assemble these independent postage stamps into a larger image (if desired) is specified by output.image_type

Valid image fields are:
* **size** = int_value (default = 0)  If you want square images for each objects (common), you just need to set this one value and the images will be size x size.  The default = 0 means that GalSim should automatically determine a good size for the image that will encompass most of the flux of the object.
* **xsize** = int_value (default = size)  If you want non-square images, you can specify xsize and ysize separately instead.  It is an error for only one of them to be non-zero.
* **ysize** = int_value (default = size)
* **pixel_scale** = float_value (default = 1.0)  The pixel scale in arcsec.  Most size parameters for the profiles are taken to be specified in arcsec.  If you would rather specify everything in pixels, just leave off the pixel_scale (or set it to 1.0) and then 1 pixel = 1 arcsec, so everything should work the way you expect.
* **random_seed** = int_value (default = 0)  The initial random seed value to use for the first object.  Each successive object gets the next integer value in sequence.  We do it this way rather than just continue the random numbers from the random number generator so that the output is deterministic even when using multiple processes to build each image.  The default = 0 means to use the time as the initial seed.
* **draw_method** = str_value (default = 'fft')  Either 'fft' or 'phot'.  'fft' means to use fast fourier transforms to calculate the convolution of the psf, the pixel and the galaxy to draw on the image.  (Technically, for some profiles, GalSim will choose to use real_space convolutions when that is expected to be faster and/or more accurate.)  phot means to use photon shooting instead, which may be faster for low S/N objects.
* **noise** = dict  Specify the kind of noise you want added to the image.
    * **type** = str_value (required)  Valid options are:
        * 'Gaussian' which uses the following fields:
            * **sigma** = float_value (either sigma or variance is required)  The rms of the noise in ADU.
            * **variance** = float_value (either sigma or variance is required)  The variance of the noise in ADU^2.
        * 'Poisson' which uses the following fields:
            * **sky_level** = float_value (required)  The sky level in ADU/arcsec^2 to use for the noise.  Note: this doesn't add this level as a background level to the image.  It just adds noise consistent with there having been this level of sky before sky subtraction.  (TODO: Add an option to have a background sky level in the final image.)
        * 'CCDNoise' which uses the following fields:
            * **sky_level** = float_value (required)  The sky level in ADU/arcsec^2 to use for the noise.
            * **gain** = float_value (default = 1.0)  The CCD gain in e-/ADU.
            * **read_noise** = float_value (default = 0.0)  The CCD read noise in ADU.
* **wcs** = dict  Specify a WCS shear to apply to the image.  (TODO: Not sure if this is implemented correctly.  Need to verify accuracy.)  (TODO: Should add in more WCS types than just a simple shear.)
    * **shear** = shear_value (required)  The shear to apply.

### input

The input field indicates where to find any files that you want to use in building the images.

Valid input fields are:
* **catalog** defines an input catalog that has values for each object.
    * **file_name** = str_value (required)  Filename of the input catalog.
    * **dir** = str_value (default = '.')  Directory catalog is in.
    * **file_type** = str_value (default = determine from extension or, if that fails, 'ASCII')  Either 'ASCII' or (TODO) 'FITS'.
    * **comments** = str_value (default = '#') The character used to indicate the start of a comment in an ASCII catalog.
* **real_catalog** defines a catalog of real galaxy images. (TODO: cf. Issue #168.  Might want this functionality to change after that issue gets more settled.  e.g. multiple files?  preload default = True?)
    * **file_name** = str_value (required)  Filename of the input catalog.
    * **dir** = str_value (default = '.')  Directory catalog is in.
    * **preload** = bool_value (default = False)  Whether to preload all the header information from the catalog fits file into memory at the start rather than reopen the fits file each time a galaxy is requested.  

### output

The output field indicates where to write the output files and what kind of output format they should be.

Valid output fields are:

## Setting values

### float_value

### int_value

### bool_value

### str_value

### angle_value

### shear_value

### shift_value