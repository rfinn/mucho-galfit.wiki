# merging data files
* KC created a wisesize branch.
* KC created a mergerNS catalogs script to combine JM's N + S catalogs and combine them into a single table.
* ~12 galaxies have data in both N and S (not sure how these are selected yet).
* Creates an object id column: `OBJID00000` through `OBJID14852`.

* input
  * paramfile.txt
    * contains prefix to use
    * where to save it
    * names of N and S catalogs
    

* output
  * wisesize_main.fits
  * currently stored at `/mnt/astrophysics/lsdr9-wisesize/wisesize_main.fits`

# setting up galfit with setup_galfit_ws.py

* what is does
  * modifies `setup_galfit.py` 
  * creates a subdirectory for each galaxy
  * unpacks fits images for each wavelength (grz, W1 through W4).
  * moves them to the subdirectory.
  * convert invar images to std image.
  * generate PSFs for WISE images (we don't current have psfs for grz images).
    * this is currently using the galaxy RA and DEC, but we could instead use the RA and DEC of the image.

* usage
  * running on draco
  * root directory: `/mnt/astrophysics/kconger_wisesize/`
* input
  * wisesize_main.fits
  * paramfile.txt - in current directory
    * contains prefix to use
    * where to save it
    * names of N and S catalogs
    * output directory is specified in paramfile.txt
    


