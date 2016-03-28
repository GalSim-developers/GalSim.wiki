The `galsim.RealGalaxy` class in GalSim uses images of galaxies from real astrophysical data (e.g. the *Hubble Space Telescope*), along with a PSF model of the optical properties of the telescope that took the
images, to simulate new galaxy images with a different (must be larger) telescope PSF.  The `galsim.COSMOSCatalog` class takes this a step further, and can simulate either realistic images or parametric models of those images.

This modelling requires external data for the galaxy images and PSF models, which is read into a `galsim.RealGalaxyCatalog` or `galsim.COSMOSCatalog` object from FITS files.  An example catalog of 100 real galaxies is in the repository itself. To get catalogs with large number of objects, the catalog to use depends on your GalSim version.

1. For GalSim version 0.5.1 and later, a set of ~56 000 real galaxy images with I<23.5, or another set of ~87 000 with I<25.2, with original PSFs, can be downloaded from the GREAT3 server:

### http://great3.jb.man.ac.uk/leaderboard/data

near the bottom, under "Other Data Files".  The tar ball for the I<23.5 sample ([COSMOS_23.5_training_sample.tar.gz](http://great3.jb.man.ac.uk/leaderboard/data/public/COSMOS_23.5_training_sample.tar.gz)) is roughly 4 GB and contains catalogs and images with a README.  The tar ball for the I<25.2 sample ([COSMOS_25.2_training_sample.tar.gz](http://great3.jb.man.ac.uk/leaderboard/data/public/COSMOS_25.2_training_sample.tar.gz)) is of similar size and format.  As of GalSim v1.3, GalSim comes with a script galsim_download_cosmos that downloads the I<23.5 sample.  GalSim v1.4 will be updated to work with both samples, with the I<25.2 sample being the default but with keyword arguments to choose between the two.

2. For GalSim version 0.5 and earlier, a set of ∼26 000 real galaxy images (for galaxies with I<22.5), with original PSFs, can be downloaded from the following Public Dropbox folder:

### https://www.dropbox.com/sh/ns2yh4q00trqs5r/JypUX8qwLw

Once you are at the Dropbox folder, download (1) the catalog file, (2) the 27 `real_galaxy_images` files, and (3) the 27 `real_galaxy_PSF_images` files.  All files in the dropbox can be downloaded at once by clicking the `Download` box at the top right corner.  (Clicking on individual files will not download the correct file.)