So there is an automatic redshift guess command, `Z`.  Pressing this is kind of dangerous if you do things wrong.  Well, dangerous as in it will simply put the wrong redshift in `00_redshift_catalog_bmep.txt`.  

Anyway, so this uses the **order in which you clicked around lines in the 2D image** to guess the redshift of an object.  It uses the 3rd character in the maskname and the filter to guess which lines should be in this image.  For instance a z1 mask in the H band will have Ha and NII.

The only lines this program knows about are:

* OII
* OIII5008, OIII4960, HB4863
* HA6565, NII6585

The Z guess for OII is not working (nor is it working for `X` command).  The program goes through and assumes that you clicked on lines _**in order of decreasing brightness**_.  So if you have something in the H band at z2, the program will assume the lines clicked correspond to OIII5008, **then** OIII, and **then** Hbeta.