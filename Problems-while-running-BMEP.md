**I'm clicking and dragging my mouse, but the profile isn't updating**

Is the horizontal line red or green?  If its red, you are still in extraction mode, and the plot will update when you hit "q" while the IDL window is selected.  You might want to reset the profile ("r").

**I'm hitting "m" but it isn't even fitting at all!**

Is the horizontal line red or green?  If its green, you are still in profile mode, and you cannot fit profiles until you go into extraction mode by hitting the "b" key with the image as the active window.  

**I have this very bad profile, but "m" doesn't seem to fit at all!  It just keeps failing.**

Well, you don't have to do a fit to extract an object.  You  can hit "n" and the program will place an object where your mouse is with some default width to extract.

**I like the profile fit, but my error bars seem too small (or big).  Whats happening?**

I don't know.  This could be a slew of different things.  Check out the page on [Testing data] to run some checks on things.

**I accidentally started the program and I want to bail without opening any images. How?**

Just put -1 instead of an actual number of an object or mask.

**I'm clicking on a mask, but nothing in the plot is changing**

Try restarting IDL. Sometimes it just bugs out and becomes unresponsive.  There isn't anything in the code that is hanging, I think.  Its just IDL being IDL.

**I zoomed in and can't zoom out. Help.**

hit `x` twice in a row without moving the mouse.  Or move to the left after initially hitting `x`.