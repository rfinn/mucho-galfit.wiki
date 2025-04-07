
# Workflow for run1maskgroup.py

### Overview of program

```
GOAL: 
- this creates a mask for a group image
- the mask is built from the r-band image
- the r-band mask is then reprojected for use with the unWISE images

INPUT:
- directory of the primary group number comes in as sys.argv[1]

PROCEDURE:
- load galaxy catalog, which must have RA and DEC columns 
  - wisesize_main.fits for WISESize
- get galaxies in FOV
- create a mask
- remove mask for galaxies in FOV
  - for WISESize, as of april 04, 2025, we don't have photometry from JM.  
    So we can just remove the SExtractor sources that are at each galaxy position.  
    This won't be perfect, but it will allow us to move forward until SGA2025 is 
    released.

USAGE:
This should be run from a directory that contains
- image
- noise image

To run:
Runs on r-band first!!!

python ~/github/mucho-galfit/run1galfitgroup.py galname 

- galname (OBJID for WISESize) should correspond to the 
  subdirectories in 
    - /mnt/astrophysics/wisesize/mg_output_wisesize (draco directory)
    - /mnt/astrophysics/rfinn/wisesize/mg_output_wisesize (grawp directory)
    - each directory has grz, W1-W4 images; all invvar images; all std images; 
      wise psfs
    - Kim has script setup_galfit_ws.py that creates these directories.  
      located in wisesize branch of mucho-galfit
```

* imports
  * halphagui:
    * `maskwrapper.py`
    * `mask1galaxy.py`
    * `imutils.py` 

* procedure
  * set up dictionaries for pixels scale, psf oversampling, mag ZP, image resolution
  * also has: minmag2fit and 
    * guess_mag - this uses the peak of the mag hist from Virgo galaxy sample

* main
  * starts at `'/mnt/astrophysics/wisesize/mg_output_wisesize/'`
  * takes subdirectory on the command line as `sys.argv[1]`
  * check that subdirectory exists
  * move to subdirectory

  * WISESize: checks if ephot exists
  * gets image, invar image and psf from subdirectories.
  * then calls `get_group_mask(image,bandpass=bandpass,overwrite=True)`
    * assumes that the r-band mask is made first

* `get_group_mask(image,bandpass=None,overwrite=True)`
  * defines the mask name from `get_maskname(image)`
    * one mask for grz images
    * one mask for WISE images
    * will reproject the r-band mask for the WISE images
  * runs `get_rband_mask` if r-band mask doesn't already exist

* `get_rband_mask(image)`
```python
def get_rband_mask(image):
    mask_image = get_maskname(image)
    m = buildgroupmask(image)
    m.build_mask()
    os.rename(m.mask_image,mask_image)

```

* `class buildgroupmask(buildmask):`
  * set up a bunch of parameters based on the image size and header
  * then call build_mask

# Create r-band and WISE masks for group images

NOTE: as of 2024-Mar-05, all of the primary galaxies are treated the same way.  The masking routine looks for all galaxies in the FOV.

### Test one galaxy on draco

Make sure repositories are up to date:
```
cd ~/github/muchogalfit-output
git pull
cd ~/github/halphagui
git pull
```

Set up python:
```
conda activate wisesize
```

Move to output directory:
```
cd /mnt/astrophysics/wisesize/mg_output_wisesize
```

```python
python ~/github/mucho-galfit/parallel/run1maskgroup.py OBJID16330
```

### Run full sample on draco
NOTE: we need to run this on draco b/c we are query the gaia server to get the positions of the stars on the FOV.

#### Create a list of input directories
```
ls -d OBJID* > PrimaryDirs.txt
```

#### Set up environment and run `parallel`
```
conda activate virgo
```
or
```
conda activate wisesize
```

```
parallel --eta python ~/github/mucho-galfit/parallel/run1maskgroup.py :::: PrimaryDirs.txt 
```
or
```
parallel --eta python /home/siena.edu/rfinn/github/mucho-galfit/parallel/run1maskgroup.py :::: PrimaryDirs.txt 
```

### Timing Info 2025-04-07
* running on subsample of 20 galaxies
* this takes about 10 seconds!