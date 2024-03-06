# Updating Workflow
* *Update* the maskwrapper.py code now queries the GAIA catalog for each source.  This means we can no longer run it on grawp because grawp won't allow a web query.
* Ryan was able to get astrophysics drive mounted on draco, so I will run the masking from there so that the routine can query the gaia catalogs.
* Need to make sure that the masks will overwrite.
* The worker scripts are `mask1galaxy.py`, which is stored in the [halphagui repository](https://github.com/rfinn/halphagui).




# Create r-band ans WISE masks for group images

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
* this will take about a half hour to complete?











### Timing Info 2024-03-02 when running on primaries with more than 1 galaxy
* 93 groups total
* Started around 18:33
* 56 completed at 18:38 (AVG = 7.8 s)
* 72 completed at 18:41 (AVG = 8.7 s)
* 84 completed at 18:49 (AVG = 13.31 s) - handful of biggies that are sucking up all the time, I guess
* 92 completed at 19:01 (AVG = 19.92 s) - M51 left???  M87?
* 93 completed at 19:04 (AVG = 21.15 s)

TOTAL TIME: 32.78 min

### Missing Galaxies
Need to write a script to identify missing galaxies.

* NGC5566_GROUP-custom-image-r.fits


# OUTDATED
# Create r-band masks for single images (non groups)




```
python ~/github/halphagui/mask1galaxy.py VFID0748
```

### Timing information from 2024-03-02
* Started at 13:07
* Finished 4000/67XX by 13:28
* Finished all by 13:48 (didn't catch the exact time, could be ~5-10 min less)
* Average time = 0.36 s 

TOTAL TIME = (0.36s) * 6780 = 40.68 min

### Run the full sample

```
parallel --eta python /home/siena.edu/rfinn/github/halphagui/mask1galaxy.py :::: Dirs.txt
```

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

