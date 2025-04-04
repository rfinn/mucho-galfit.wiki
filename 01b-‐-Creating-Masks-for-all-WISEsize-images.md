
# Workflow for run1maskgroup.py

### Overview of program

```
'''
GOAL: 
- this creates a mask for a group image
- the mask is built from the r-band image
- the r-band mask is then reprojected for use with the unWISE images

INPUT:
- directory of the primary group number comes in as sys.argv[1]

PROCEDURE:
- load galaxy catalog 
  - vf_v2_main.fits for Virgo
  - wisesize_main.fits for WISEsize
- get galaxies in FOV
- create a mask
- remove mask for galaxies in FOV
  - for virgo, we use JM's ephot catalog to remove any masked pixels within galaxy's
    ellipse, but we keep the masks for gaia stars.
  - for WISEsize, as of april 04, 2025, we don't have photometry from JM.  
    So we can just remove the SExtractor sources that are at each galaxy position.  
    This won't be perfect, but it will allow us to move forward until SGA2025 is 
    released.

USAGE:
This should be run from a directory that contains
- image
- noise image

To run:
Run on r-band first!!!

python ~/github/virgowise/run1galfitgroup.py galname 

- galname (should be the VFID for Virgo and) should correspond to the 
  subdirectories in 
  - Virgo: /mnt/astrophysics/rfinn/muchogalfit-output (grawp directory)
    - each subdirectory has an input file that is created by setup_galfit.py
  - WISEsize: 
    - /mnt/astrophysics/wisesize/mg_output_wisesize (draco directory)
    - /mnt/astrophysics/rfinn/wisesize/mg_output_wisesize (grawp directory)
    - each directory has grz, W1-W4 images; all invvar images; all std images; 
      wise psfs
    - Kim has script setup_galfit_ws.py that creates these directories.  
      in wisesize branch of mucho-galfit

'''
```

### Input Files
The program will now look for the input files for either the WISEsize sample or Virgo sample.  The code looks for the `mg_output_wisesize` directory in the current path, and if it's found, it will try to load the information for WISEsize.

```python
# first option is for running with wiseSize
if 'mg_output_wisesize' in cdir:
    # open paramfile.txt
    param_file = '/mnt/astrophysics/wisesize/github/mucho-galfit/paramfile.txt'
    #create dictionary with keyword and values from param textfile
    param_dict={}
    with open(param_file) as f:
        for line in f:
            try:
                key = line.split()[0]
                val = line.split()[1]
                param_dict[key] = val
            except:
                continue
            
    MAIN_CATALOG = main_catalog
    ELLIPSE_CATALOG = None
    OBJID_COLNAME = 'OBJID'

else:
    catalogdir='/mnt/astrophysics/catalogs/Virgo/v2/'
    # read in virgo catalog
    etablename = 'vf_v2_legacy_ephot.fits'
    maintablename = 'vf_v2_main.fits'

    MAIN_CATALOG = catalogdir+maintablename
    ELLIPSE_CATALOG = catalogdir+etablename
    OBJID_COLNAME = 'VFID'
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
  * starts at `'/mnt/astrophysics/rfinn/muchogalfit-output/'`
  * takes subdirectory on the command line as `sys.argv[1]`
  * check that subdirectory exists
  * move to subdirectory
  * then opens: 
```python
    # read in virgo catalog
    tablename = 'vf_v2_legacy_ephot.fits'
    maintablename = 'vf_v2_main.fits'
    # directory structure on grawp
    catalogdir='/mnt/astrophysics/rfinn/catalogs/Virgo/v2/'
    try:
        
        etab = Table.read(catalogdir+tablename)
        maintab = Table.read(catalogdir+maintablename)        
        
        aphys = '/mnt/astrophysics/rfinn/'
    except FileNotFoundError:
        try:
            # test to see if running on Virgo VMS or draco
            catalogdir='/mnt/astrophysics/catalogs/Virgo/v2/'
            etab = Table.read(catalogdir+tablename)
            maintab = Table.read(catalogdir+maintablename)        
            aphys = '/mnt/astrophysics/'        
        except FileNotFoundError: # 
            print("ERROR: problem locating astrophysics drive - exiting")
            sys.exit()

    matchflag = etab['VFID'] == vfid
    
    if np.sum(matchflag) < 1:
        print("ERROR: did not find a matching VFID for ",vfid)
    matchindex = np.arange(len(etab))[matchflag][0]
    
```
  * checks if galaxy is in a group based on JM's ephot table.
  * gets image, invar image and psf from JM's files.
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
conda activate virgo
```

Move to output directory:
```
cd /mnt/astrophysics/muchogalfit-output 
```

```
python ~/github/mucho-galfit/parallel/run1maskgroup.py VFID0711
```


### Run full sample on draco
NOTE: we need to run this on draco b/c we are query the gaia server to get the positions of the stars on the FOV.

```
conda activate virgo
```

```
parallel --eta python ~/github/mucho-galfit/parallel/run1maskgroup.py :::: PrimaryDirs.txt 
```

### Timing Info 2024-03-05
* running on all primary galaxies
* this takes about a half hour (32.7 min) to complete


```
ETA: 0s Left: 0 AVG: 0.31s  local:0/6323/100%/0.3s 
```










### Missing Galaxies
Need to write a script to identify missing galaxies.

* NGC5566_GROUP-custom-image-r.fits


# Creating Masks for Full WISEsize Sample


# Old Notes for Running from grawp

### loading modules
```
module load gnu9
module load Python3
```

### moving to the directory
Just updated to run in parallel using ```mksbatchfilemasks.py```

On grawp, the output directory is:
```
cd /mnt/astrophysics/rfinn/muchogalfit-output 
```

The worker code for this is housed in the halphagui repo because it uses the maskwrapper.py program from there.

### Test one galaxy


```
cd /mnt/astrophysics/rfinn/muchogalfit-output 
```

```
python3 /home/siena.edu/rfinn/github/halphagui/mask1galaxy.py VFID0748
```

Had to update code to work around not having ginga...  all good now

### Run a test sample

```
python3 ~/github/mucho-galfit/parallel/mksbatchfilemasks.py --testsample
```

Check the script.  If all is ok, then run:
```
python3 ~/github/mucho-galfit/parallel/mksbatchfilemasks.py --testsample --submit
```

### Run full sample

```
python3 ~/github/mucho-galfit/parallel/mksbatchfilemasks.py --submit
```

### Clean up log files

```
mkdir job-masks
mv job.out.* job-masks/.
```


## Alternate method for running in parallel
I am not sure what was going wrong, but something seems to be set up differently in the environment when I try to run the code with sbatch.  I executed the program using `parallel` instead.  This is definitely not ideal, especially on the HPC.  Would be better to run with `parallel` on draco, but I first need to be able to mount the astrophysics drive from draco.  I emailed Ryan and Angelo to see if they can tell me how to do that.

