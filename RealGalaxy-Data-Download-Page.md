The `galsim.RealGalaxy` class in GalSim uses images of galaxies from real astrophysical data (e.g. the *Hubble Space Telescope*), along with a PSF model of the optical properties of the telescope that took the
images, to simulate new galaxy images with a different (must be larger) telescope PSF.  

This modelling requires external data for the galaxy images and PSF models, which is read into a `galsim.RealGalaxyCatalog` object from FITS files.  An example catalog of 100 real galaxies is in the repository itself; a set of ∼26 000 real galaxy images, with original PSFs, can be downloaded from the following Public Dropbox folder:

### https://www.dropbox.com/sh/ns2yh4q00trqs5r/JypUX8qwLw