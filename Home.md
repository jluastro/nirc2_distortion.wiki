### Welcome to the NIRC2 Distortion wiki! ###

This is intended to be a repository for NIRC2 distortion solutions. Please submit and issue or email jessica.lu [at] hawaii.edu with questions.

***

#### NIRC2 Narrow Camera Distortion Solution - post 2015 April 13

See Service et al., submitted for details on solution construction. 

* [Distortion in X](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_X_post20150413_v1.fits)
* [Distortion in Y](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_Y_post20150413_v1.fits)
* [Distortion Uncertainty in X](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_Xerr_resid_post20150413_v1.fits)
* [Distortion Uncertainty in Y](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_Yerr_resid_post20150413_v1.fits)

#### NIRC2 Narrow Camera Distortion Solution - pre 2015 April 13

See [Yelda et al. 2010](https://ui.adsabs.harvard.edu/#abs/2010ApJ...725..331Y/abstract) for details on solution construction. 

* [Distortion in X](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_X_pre20150413_v1.fits)
* [Distortion in Y](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_Y_pre20150413_v1.fits)
* [Distortion Uncertainty in X](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_Xerr_resid_pre20150413_v1.fits)
* [Distortion Uncertainty in Y](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_Yerr_resid_pre20150413_v1.fits)

Note, all files above are zipped FITS files with 1024 x 1024 arrays containing a map of the distortion. Within the distortion maps, each pixel specifies the required shift (in pixels) to undistort a NIRC2 image. Uncertainty maps include both statistical measurement error and residual systematic error, which has a magnitude of 0.1 pix.

#### Correcting Distortion

Python code to undistort individual frames using the IRAF package drizzle: [nirc2dewarp.py](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2dewarp.py) (Last updated: 2010 Nov. 20) 
We thank Shelley Wright for her help with this code. 

Also see notes at: [AstroBetter](http://www.astrobetter.com/wiki/tiki-index.php?page=NIRC2+Distortion+Correction) 

#### Position Angle
![NIRC2 Position Angle](https://raw.githubusercontent.com/wiki/jluastro/nirc2_distortion/nirc2_pa.png)
