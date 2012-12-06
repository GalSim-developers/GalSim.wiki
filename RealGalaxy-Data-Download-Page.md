The `galsim.RealGalaxy` class in GalSim uses images of galaxies from real astrophysical data (e.g. the *Hubble Space Telescope*), along with a PSF model of the optical properties of the telescope that took the
images, to simulate new galaxy images with a different (must be larger) telescope PSF.  

This modelling requires external data for the galaxy images and PSF models, which is read into a `galsim.RealGalaxyCatalog` object from FITS files.  An example catalog of 100 real galaxies is in the repository itself; a set of ∼26 000 real galaxy images, with original PSFs, can be downloaded from the following Public Dropbox folder:

### https://www.dropbox.com/sh/ns2yh4q00trqs5r/JypUX8qwLw

Once you are at the Dropbox folder, download (1) the catalog file, (2) the 27 `real_galaxy_images` files, and (3) the 27 `real_galaxy_PSF_images` files.  All files in the dropbox can be downloaded at once by clicking the `Download` box at the top right corner.  (Clicking on individual files will not download the correct file.)