To create a SFR map, I used a correlation between FUV plus 24 micron emission and SFR derived by Hao et al. (2011). 

SFR =4.46\times10^{-44}[L(FUV)_{\rm obs}+3.89L(24\mu m)],

Step by Step:

1) Downloading FUV, NUV and mips24 maps from NED webpage

2) Removing background emission using Montage

3) Convolving both FUV and NUV data to have a same resolution as the MIPS24 (Iused Aniono convolution kernels and IDL code)

4) Re-grid both FUV and NUV data to have a same pixel size as the MIPS24 (1.5’’)

5) To correct for foreground stellar emission; masked out all the pixels in FUV map with I(NUV)/I(FUV) > 15 (Leroy et al. 2008)

6) Maked out the same regions in MIPS24, too!

7) All these map has a unit of MJy/sr we should change it to erg/s 
(http://coolwiki.ipac.caltech.edu/index.php/Units)

8) For distance I used 6.806 Mpc  mean distance from NED or 4.79 MPC (Karachentsev et al. 2007)
For v0; FUV :1.961d15Hz ; NUV: 1.297d15Hz ; MIPS24: 1.24678d13Hz

9) Create  a SFR

10) Calculate the total SFR. 