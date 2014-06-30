So, running this program should be fairly simple.

    .com bmep
    bmep

and for MOSDEF:

    .com bmep
    bmep_mosdef

This should bring up a list of masks (all of the folders in your `MOSFIRE_DRP_2D` path). Select the number of the mask you wish to reduce (or -1 to exit). Then, select the object or objects you want to reduce.  This will open all 2d fits files for this object (so, all the filters).

**Profile mode**

This should bring up two images in one window. The bottom image is the science frame and the top one is the signal to noise image cut so that below 2 is black and above that is white. This top image really helps pick out emission lines and signal that are significant. Also this image is the absolute value, so the negatives should also show up if the line is sufficiently bright.

If your `BMEP_MOSFIRE_DRP_MASKS` path is setup correctly, there will be a one pixel wide line drawn across one row.  This marks the _expected_ position of the object in your slit.

So, now that you have an image displayed, take your mouse and click and drag then release the mouse across where you see signal. This adds the columns where you clicked and where you released together.  This will also bring up a plot that shows these columns binned. You can continue to add columns to this plot by clicking and dragging elsewhere on the image of the spectrum. Once you have a satisfactory profile, hit `e`. (to be clear, the *y*-axis of the image is the *x*-axis of the plot)

If the object has some continuum, you can press `c` to switch to "continuum mode"  this throws out half of the columns with the highest noise.  "noise" as being defined as the sum of the variance of each column.  There is a visualization of the rejected columns on the plot when you use this mode.  The noise is plotted and the columns above the red line are not used to measure the profile.  The x-axis of this plot is just column number where 0 corresponds to the left most column clicked.

**Extraction mode**

Once you hit "e", the program enters a loop that won't exit until you press "q" while the idl window is selected. This is supposed to be similar to the IRAF method of extracting spectra. Hit "m" while your mouse is hovering over the spectrum's profile to fit a gaussian to that data (initial guess for the center is where your mouse is). The results of the fit should print to the screen. If the fit was successful, three lines should be drawn, one at the center, and two at the two extremes that will be extracted. To extract this spectrum hit "e" and to save it hit "S". Note that all of these commands must be entered by typing into the IDL prompt, but they use mouse input, so both windows must be visible on your screen.

There are [many more commands](https://github.com/mynameismunka/bmep/wiki/Useful-commands) you can issue. Type "?" or "h" to see a listing of the other commands and a short description of what each does.  Some common commands should be exactly like the IRAF 