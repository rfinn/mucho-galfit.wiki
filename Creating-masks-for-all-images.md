# Updating Workflow


*Update* the maskwrapper.py code now queries the GAIA catalog for each source.  This means we can no longer run it on grawp because grawp won't allow a web query.

* I emailed Ryan to see if we can mount astrophysics on draco.  I can then run the masking code on draco, and run galfit on grawp once the masking is complete.

* I just tested, and on mask worked ok.  Not sure if gaia catalogs are there already, or if we ran masking previously on the virgo vms.

* Need to pass ellipse parameters into maskwrapper, so will need to access john's phot file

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

# What about images in groups?

TODO: This will not create the masks for images in groups.  Need to revisit this!