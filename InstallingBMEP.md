# Introduction 
To install bmep:

1. Needed software:
 * [IDL](http://www.exelisvis.com/ProductsServices/IDL.aspx) 8.1 or higher
 * [Git](http://git-scm.com/book/en/Getting-Started-Installing-Git)
1. Install the following IDL libraries:
 * [Astronomy library](http://idlastro.gsfc.nasa.gov/)
 * [Mpfit library](http://www.physics.wisc.edu/~craigm/idl/fitting.html)
 * [Coyote library](http://www.idlcoyote.com/documents/programs.php)
1. Navigate to your working IDL directory
1. type `>git clone https://github.com/billfreeman44/bmep.git` 
 * This should make a folder called `bmep` within this directory.  Add this folder to your IDL path for the programs to work
1. setup your enviornments ([Setting up Environments ](https://github.com/mynameismunka/bmep/wiki/Setting-up-Enviornments))
1. move your `*_Slitlist.txt` files into a folder named `00mask_info` that is in the same folder as your 2D data (`BMEP_MOSFIRE_DRP_2D`).  Masks should be named `[maskname]_SlitList.txt'` (with that capitalization).
1. test the code by starting idl and running
 * `.com bmep`
 * `bmep_test`
it should count from 0 to 10 without errors. [Click here](https://github.com/billfreeman44/bmep/wiki/Issues-running-BMEP_test) if you have issues while running `bmep_test`
1. To update the code, cd into the bmep directory and type `git pull`