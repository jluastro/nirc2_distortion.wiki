### Welcome to the NIRC2 Distortion wiki! ###

This is intended to be a repository for NIRC2 distortion solutions. Please submit and issue or email jessica.lu [at] hawaii.edu with questions.

#### Table of Contents
* [Solution - Post 2015 April 13](#dist_post2015)
* [Solution - Pre 2015 April 13](#dist_pre2015)
* [Position Angle](#pos_angle)
* [Plate Scale](#scale)
* [Cite](Home#cite)

***

#### <a name="dist_post2015"></a> NIRC2 Narrow Camera Distortion Solution - post 2015 April 13

See Service et al., submitted for details on solution construction. 

* [Distortion in X](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_X_post20150413_v1.fits)
* [Distortion in Y](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_Y_post20150413_v1.fits)
* [Distortion Uncertainty in X](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_Xerr_resid_post20150413_v1.fits)
* [Distortion Uncertainty in Y](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_Yerr_resid_post20150413_v1.fits)

#### <a name="dist_pre2015"></a> NIRC2 Narrow Camera Distortion Solution - pre 2015 April 13

See [Yelda et al. 2010](https://ui.adsabs.harvard.edu/#abs/2010ApJ...725..331Y/abstract) for details on solution construction. 

* [Distortion in X](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_X_pre20150413_v1.fits)
* [Distortion in Y](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_Y_pre20150413_v1.fits)
* [Distortion Uncertainty in X](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_Xerr_resid_pre20150413_v1.fits)
* [Distortion Uncertainty in Y](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2_distort_Yerr_resid_pre20150413_v1.fits)

Note, all files above are zipped FITS files with 1024 x 1024 arrays containing a map of the distortion. Within the distortion maps, each pixel specifies the required shift (in pixels) to undistort a NIRC2 image. Uncertainty maps include both statistical measurement error and residual systematic error, which has a magnitude of 0.1 pix.

#### <a name="correct_dist"></a> Correcting Distortion 

Python code to undistort individual frames using the IRAF package drizzle: [nirc2dewarp.py](https://github.com/jluastro/nirc2_distortion/blob/master/nirc2dewarp.py) (Last updated: 2010 Nov. 20) 
We thank Shelley Wright for her help with this code. 

Also see notes at: [AstroBetter](http://www.astrobetter.com/wiki/tiki-index.php?page=NIRC2+Distortion+Correction) 

#### <a name="pos_angle"></a> Position Angle  

The NIRC2 position angle (PA) is defined as the angle of the NIRC2 y-axis on the sky measured East of North. The true NIRC2 PA = ROTPOSN - INSTANGLE - \beta as illustrated below.
![NIRC2 Position Angle](https://raw.githubusercontent.com/wiki/jluastro/nirc2_distortion/nirc2_pa.png)
The values of beta are:
* 0.252 +/- 0.009 degrees prior to 2015 April 13
* 0.262 +/- 0.020 degrees after 2015 April 13

Here are two examples of how this angle offset should be applied:

> *Example 1:* For ROTPOSN - INSTANGL = 0, rotate your NIRC2 image by 0.252° clockwise to get North up.

> *Example 2:* For a specified PA (ROTPOSN-INSTANGL) of α, rotate your NIRC2 image by α - 0.252° counterclockwise to get North up.

See [Yelda et al. 2010](https://ui.adsabs.harvard.edu/#abs/2010ApJ...725..331Y/abstract) for more details.

### <a name="scale"></a>  Plate Scale 

* 9.952 +/- 0.002 mas/pixels prior to 2015 April 13
* 9.971 +/- 0.004 +/- 0.001 mas/pixels after 2015 April 13

### <a name="cite" id="cite"></a> Acknowledgements 

Please cite Yelda et al. 2010 and Service et al., submitted when using these distortion solutions.

ADD FUNDING AND ACKNOWLEDGEMENTS