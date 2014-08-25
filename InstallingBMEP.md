# Introduction 
To install bmep:

1. Get IDL 8.1 or higher
1. Install the following IDL libraries:
 * Astronomy library
 * Mpfit library
 * coyote library
1. Navigate to your working IDL directory
1. type `>git clone https://github.com/billfreeman44/bmep.git` (or put `https://github.com/billfreeman44/bmep/archive/master.zip` into a web browser if you don't like git)
 * This should make a folder called `bmep` within this directory.  This folder must be in your path for the programs to work
1. setup your enviornments ([Setting up Environments ](https://github.com/mynameismunka/bmep/wiki/Setting-up-Enviornments))
1. move your `*_Slitlist.txt` files into a folder named `00mask_info` that is in the same folder as your 2D data (`BMEP_MOSFIRE_DRP_2D`).  Masks should be named `[maskname]_SlitList.txt'` (with that capitalization).
1. test the code by starting idl and running
 * `.com bmep`
 * `bmep_test`
it should count from 0 to 10 without errors.
1. To update the code, cd into the bmep directory and type `git pull`