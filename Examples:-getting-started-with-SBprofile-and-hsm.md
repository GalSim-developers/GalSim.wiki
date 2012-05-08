**N.B. Page has been updated to refer to the new version of the code with the Image class that allows python to talk to SBProfile functions.  If you still have some old version of the code, then replace all instances below of "python SBDraw.py" with "sbdraw".**

**Note as of May 8, the C++ MeasShape and MeasMoments codes have been disabled.  There are replacements in Python with slightly different syntax - page to be updated to reflect this soon!**

This page includes a short guide for people who want some usage examples for the codes in examples/ that come with SBProfile (SBDraw.py) and the HSM shapes code (meas_moments and meas_shape).  It assumes you've built the code and have executables SBDraw.py, meas_moments, and meas_shape.

Let's say I want to play with an example case corresponding to a Sersic profile with n=2, with half-light radius of 2 units and a pixel scale of 0.2 units, which has been sheared by (0.2, 0.2).  To generate this test case, use the command

python SBDraw.py "sersic 2 2 S 0.2 0.2" test1.fits 0.2

Here, the 2=sersic index, the next 2=half-light radius, the "S 0.2 0.2" tells sbdraw that you want to shear by (0.2, 0.2), the output file is test1.fits, and the final 0.2 indicates the pixel scale.  Note that we have only made a sersic profile and sampled it at the 0.2 pixel scale, we did not actually convolve with a pixel response.  Thus, if we measure its adaptive moments using

meas_moments test1.fits 

the result is

0     15.031979     10.016481      2.503942      0.200232      0.199928 078       5.765417    104.000000    104.000000

The 0 indicates a successful measurement of adaptive moments.  The next 3 numbers are Mxx, Myy, Mxy.  The following 2 numbers are (e1, e2) = (0.200232, 0.199928).  The 078 is the number of iterations needed, the 5.765417 gives a measure of the flux included in the best-fit elliptical Gaussian, and (104, 104) is the centroid.  The key thing to note here is that since adaptive moments do not take into account pixel response, and the image was generated without a pixel response, the resulting ellipticity is within a few x 10^{-4} of the one we expect from sbdraw.

If I want to include the pixel response function in the image, then I can say

python SBDraw.py "(sersic 2 2 S 0.2 0.2) * box 0.2" test2.fits 0.2

The "* box 0.2" tells sbdraw to convolve the sersic profile with a box with scale length 0.2, the same as our pixel scale.  If I measure the moments of the result, using

meas_moments test2.fits 

then the result 
0     20.041256     13.413351      3.314006      0.198116      0.198120 057       6.359712    128.000000    128.000000
indicates an ellipticity of (0.198116, 0.198120), slightly rounder than the true ellipticity because of the pixel response.   Now let's say I want a Gaussian PSF with sigma=0.4, and want to carry out PSF correction.  I first make the PSF-convolved galaxy image:

python SBDraw.py "(sersic 2 2 S 0.2 0.2) * (gauss 0.4) * box 0.2" test3.fits 0.2

and the PSF image:

python SBDraw.py "(gauss 0.4) * box 0.2" testpsf3.fits 0.2

which I then run through the regaussianization code:

meas_shape test3.fits testpsf3.fits 128 128 0.01 REGAUSS 0.0

with the following result:

0   0.200077041   0.200071638 e   1.000000000   0.861715334   0.116515591   5.366286050  18.946582670

The 0 indicates a successful measurement, and the PSF-corrected galaxy shape is (0.200077041, 0.200071638) which is quite close to the real value of (0.2, 0.2).  (The "e" says that this shape measurement method returns an ellipticity, not a shear.)  The resolution factor of 0.8617 means that this galaxy is quite well-resolved, which is visually apparent from the image.  We could also run KSB using

meas_shape test3.fits testpsf3.fits 128 128 0.01 KSB 0.0

and the result is:

0   0.103494036   0.103491005 g   1.000000000   0.856958479   0.143650893   5.343230224  15.386530723

For KSB, the "g" indicates that the shape measurement method is telling us a shear, which is 0.10349 per component.

The PSF correction is quite important despite the fact that the galaxy is fairly well-resolved.  We can see this if we measure the adaptive moments of test3.fits:

meas_moments test3.fits 

tells me that the shape of the PSF-convolved galaxy is (0.1568, 0.1568).

