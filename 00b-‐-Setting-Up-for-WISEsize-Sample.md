# merging data files with [merge_ns_catalogs.py](https://github.com/rfinn/mucho-galfit/blob/wisesize/merge_ns_catalogs.py)
* KC created a wisesize branch.
* KC created a script to combine JM's N + S catalogs and combine them into a single table.
* A few galaxies have data in both N and S (not sure how these are selected yet).
* Creates an object id (OBJID) column: `OBJID00000` through `OBJIDxxxxx`, where xxxxx is the length of the combined catalog.

* input
  * paramfile.txt --> required variables will be in bold text below
    * **main_dir (base directory where code is found and outputs will go)**
    * path_to_scripts (main_dir+path_to_scripts is the path for mucho-galfit code)
    * path_to_images (main_dir+path_to_images will contain all of the individual OBJIDXXXXX directories)
    * **data_root_dir (base directory for where JM SGA2025 images are stored)**
    * tile_path (main_dir+tile_path is the location of tiles.fits, which is needed for unWISE PSF code)
    * **north_cat_name/south_cat_name (names of north and south catalogs, located in data_root_dir)**
    * **main_catalog (full path to the main, merged catalog. if does not exist, merge_ns_catalogs.py will generate table and save it here.)**
    * **phot_catalog (full path to the elliptical photometry catalog, or where we want the placeholder to be written)**
    * **[remaining variables contain names of the table columns for such information as objid and objname]**

* navigate to mucho-galfit directory, and run:
`python merge_ns_catalogs.py`

* output
  * wisesize_main.fits
  * currently being written to `/mnt/astrophysics/lsdr9-wisesize/wisesize_main.fits`
  * if ephot table does not exist, placeholder will be saved to phot_catalog. 
    * will contain generic flags which treat every galaxy as an isolated "primary" galaxy
      * group_primary_flag = True
      * group_mult = 1
      * group_name = OBJID
    * run1galfitgroup.py does NOT use ephot group flags -- instead matches RA&DEC of image dimensions with RA&DEC of galaxy centers to find galaxies in the image FOV, then treats every galaxy in the FOV as a Sersic Object in the GALFIT input script.


# setting up galfit with [setup_galfit_ws.py](https://github.com/rfinn/mucho-galfit/blob/wisesize/utils/setup_galfit_ws.py)

* Procedure
  * modified version of `setup_galfit.py` 
  * for every galaxy:
    * creates a subdirectory for each galaxy (OBJID00000 through OBJIDxxxxx), placed in main_dir+path_to_images
    * unpacks fits images for each wavelength (grz, W1 through W4).
    * moves these and invar images to the subdirectory.
    * convert invar images to std image.
    * generates PSFs for WISE images (SGA2025 has PSFs! will be using those instead).
      * uses RA and DEC of the image to extract coadd IDs for PSFs
    * converts JM's SGA2025 *maskbits.fits file to r-band and WISE masks
    * generates galsFOV.txt file comprising galaxies in the primary galaxy's field-of-view

* Usage
  * running on draco
  * root directory: `/mnt/astrophysics/wisesize/`
* input
  * wisesize_main.fits
  * paramfile.txt --> required variables will be in bold text below
    * **main_dir (base directory where code is found and outputs will go)**
    * path_to_scripts (main_dir+path_to_scripts is the path for mucho-galfit code)
    * **path_to_images (main_dir+path_to_images will contain all of the individual OBJIDXXXXX directories)**
    * **data_root_dir (base directory for where JM SGA2025 images are stored)**
    * **tile_path (main_dir+tile_path is the location of tiles.fits, which is needed for unWISE PSF code)**
    * **north_cat_name/south_cat_name (names of north and south catalogs, located in data_root_dir)**
    * **main_catalog (full path to the main, merged catalog. if does not exist, merge_ns_catalogs.py will generate table and save it here.)**
    * phot_catalog (full path to the elliptical photometry catalog, TBD.)
    * **objid_col (name of objid column in main_catalog)**

## Running in series:
* navigate to /github/mucho-galfit/utils directory, and run:
`python setup_galfit_ws.py`

## Running in parallel:
* navigate to /github/mucho-galfit/utils directory, and run:
`python getprimarydirs.py`   #this will create PrimaryDirs.txt, which the next line requires to create/reference OBJIDs
* then, navigate to /github/mucho-galfit/parallel directory, and run:
`parallel --eta python run1directory.py {} :::: /mnt/astrophysics/wisesize/galfit_20251104/PrimaryDirs.txt`
    * this assumes that your output destination directory is named galfit_20251104 in the paramfile.txt file

* output
  * subdirectory for each galaxy, named according to their OBJID
  * in each subdirectory,
    * W1-4, griz images as available
    * W1-4, griz invar files as available
    * W1-4, griz noise files as available
    * W1-4 unWISE PSFs
    * galsFOV.txt
    * r-band, WISE masks
    * Legacy optical JPG of galaxy




