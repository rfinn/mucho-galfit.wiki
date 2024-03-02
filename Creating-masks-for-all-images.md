# Updating Workflow

* Ryan was able to get astrophysics drive mounted on draco, so I will run the masking from there so that the routine can query the gaia catalogs.

* Need to make sure that the masks will overwrite.

* The worker scripts are `mask1galaxy.py`, which is stored in the [halphagui repository](https://github.com/rfinn/halphagui).

# Create r-band masks for single images (non groups)

### Test one galaxy on draco

```
conda activate virgo
```

Move to output directory:
```
cd /mnt/astrophysics/muchogalfit-output 
```

```
python ~/github/halphagui/mask1galaxy.py VFID0748
```

### Timing information from 2024-03-02
* Started at 13:07
* Finished 4000/67XX by 13:28
* Finished all by 13:48 (didn't catch the exact time, could be ~5-10 min less)


### Run the full sample

```
parallel --eta python /home/siena.edu/rfinn/github/halphagui/mask1galaxy.py :::: Dirs.txt
```

# Create r-band masks for group images


### Test one galaxy


```
python ~/github/mucho-galfit/parallel/run1maskgroup.py VFID0711
```


### Run full sample

```
conda activate virgo
```

```
parallel --eta python ~/github/mucho-galfit/run1maskgroup.py :::: groupPrimaryVFID.txt
```

### Timing Info 2024-03-02

* Started around 18:33


# Notes

*Update* the maskwrapper.py code now queries the GAIA catalog for each source.  This means we can no longer run it on grawp because grawp won't allow a web query.

* I emailed Ryan to see if we can mount astrophysics on draco.  I can then run the masking code on draco, and run galfit on grawp once the masking is complete.

* I just tested, and on mask worked ok.  Not sure if gaia catalogs are there already, or if we ran masking previously on the virgo vms.

* Need to pass ellipse parameters into maskwrapper, so will need to access john's phot file


Oddly, this runs fine on grawp.  Maybe this is b/c I previously downloaded the gaia catalogs?  or is it just using the bright star catalogs?  need to check on this.  ideally, I would run this on draco instead, but I need to be able to mount the astrophysics drive from draco.

# Running from grawp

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

# Test one galaxy


```
cd /mnt/astrophysics/rfinn/muchogalfit-output 
```

```
python3 /home/siena.edu/rfinn/github/halphagui/mask1galaxy.py VFID0748
```

Had to update code to work around not having ginga...  all good now

# Run a test sample

```
python3 ~/github/mucho-galfit/parallel/mksbatchfilemasks.py --testsample
```

Check the script.  If all is ok, then run:
```
python3 ~/github/mucho-galfit/parallel/mksbatchfilemasks.py --testsample --submit
```

# Run full sample

```
python3 ~/github/mucho-galfit/parallel/mksbatchfilemasks.py --submit
```

# Clean up log files

```
mkdir job-masks
mv job.out.* job-masks/.
```


# Alternate method for running in parallel
I am not sure what was going wrong, but something seems to be set up differently in the environment when I try to run the code with sbatch.  I executed the program using `parallel` instead.  This is definitely not ideal, especially on the HPC.  Would be better to run with `parallel` on draco, but I first need to be able to mount the astrophysics drive from draco.  I emailed Ryan and Angelo to see if they can tell me how to do that.



# What about images in groups?

TODO: This will not create the masks for images in groups.  Need to revisit this!