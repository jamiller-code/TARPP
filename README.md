# TARPP
Telescope Agnostic Relative Photometry Program (TARPP) - Code to allow anyone to perform aperture and relative photometry on astronomical images. Whatever your telescope, TARPP has got you covered!

The code has been tested on Python versions 3.12+, although it may function on earlier Python 3 versions.
Required modules include numpy, matplotlib, pandas, astropy, and photutils.

This space will be updated to include example use cases. While this code was designed with active galactic nuclei in mind, this code can, in theory, work on any varying astronomical target. 


In order to properly set up the code to funciton, some additional prerequisites must be configured. 
First, a list of files should be prepared. This list should have the full paths to the files to be used, organized in order of observation. As an example, it should look like...
/Path/To/File1.fits
/Path/To/File2.fits
/Path/To/File3.fits
and so on. 

The code assumes you are working with fits files, and thus have information stored in a header. The first parameter to set in your Runfile is the header_index.
Some fits files have multiple headers, so this specifies which one to use. If you are unsure, leave at 0 to start. 
header_index = 0 #This is the index in your header file. If there is only one header in your files, leave the value at 0.

The next is h_fwhm, or the header keyword corresponding to the Full-Width at Half-Max that occured when your image is taken. Generally this is included on headers, but images can be used if this information is not preserved (See Kwargs).
h_fwhm = "FWHM_BIN" #header keyword for the image fwhm

h_exposure looks for the total exposure time of your observations, and uses it to find the electron count/second of your sources.
h_exposure = "EXPTIME"#header keyword for image exposure
Next is the date
h_date = "DATE-OBS"#A date (like 01/01/2001), used for image categorization

#h_JD is the Julian date of the image observation. Can also be MJD or HJD or whatever system you prefer, it just can't be a date like YYYY-MM-DD
h_JD = "MJD-OBS"#Julian date of image observation

#h_gain is the gain of your telescope. You can also just input a number here if you know the value used on your telescope. Units should be in electrons/ADU.
h_gain = 'GAIN' #Gain of the telescope.


Aperture Photometry is the first step. 
