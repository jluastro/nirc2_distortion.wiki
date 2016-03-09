### Welcome to the NIRC2 Distortion wiki! ###

This is intended to be a repository for NIRC2 distortion solutions.

***

#### NIRC2 Narrow Camera Distortion Solution - post 2015 April 13

See Service et al., submitted for details on solution construction. 

* Distortion in X
* Distortion in Y
* Distortion Uncertainty in X
* Distortion Uncertainty in Y

#### NIRC2 Narrow Camera Distortion Solution - pre 2015 April 13

See [Yelda et al. 2010](https://ui.adsabs.harvard.edu/#abs/2010ApJ...725..331Y/abstract) for details on solution construction. 

* Distortion in X
* Distortion in Y
* Distortion Uncertainty in X
* Distortion Uncertainty in Y

Note, all files above are zipped FITS files with 1024 x 1024 arrays containing a map of the distortion. Within the distortion maps, each pixel specifies the required shift (in pixels) to undistort a NIRC2 image. Uncertainty maps include both statistical measurement error and residual systematic error, which has a magnitude of 0.1 pix.

#### Correcting Distortion

Python code to undistort individual frames using the IRAF package drizzle: nirc2dewarp.py (Last updated: 2010 Nov. 20) 
We thank Shelley Wright for her help with this code. 

Also see notes at: [AstroBetter](http://www.astrobetter.com/wiki/tiki-index.php?page=NIRC2+Distortion+Correction) 
