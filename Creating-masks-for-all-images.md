
# Running from grawp

### loading modules
```
module load gnu9
module load Python3
```

### moving to the directory
Just updated to run in parallel using ```mksbatchfilemasks.py```

```
cd /mnt/astrophysics/muchogalfit-output 
```

The worker code for this is housed in the halphagui repo because it uses the maskwrapper.py program from there.

# Test one galaxy


```
cd /mnt/astrophysics/muchogalfit-output 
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