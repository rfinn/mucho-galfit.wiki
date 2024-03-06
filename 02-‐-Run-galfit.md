# Overview
* all primary targets are handled the same way

# Run on a test galaxy
On draco
```
cd /mnt/astrophysics/muchogalfit-output
```

```
python ~/github/mucho-galfit/parallel/run1galfitgroup.py VFID0077 W3
```


# Running galfit on a test sample

The worker program is `run1galfitgroup.py`.  

### Test one one galaxy

On draco, move to output directory:
```
cd /mnt/astrophysics/muchogalfit-output
```

Then run code on one group.
```
python ~/github/mucho-galfit/parallel/run1galfitgroup.py VFID0711 W1
```


### Run a test script


Run this in the output directory that has a subfolder for each galaxy:

```
cd /mnt/astrophysics/rfinn/muchogalfit-output
```

Then run `mksbatchgroups.py`
```
finn@grawp:/mnt/astrophysics/rfinn/muchogalfit-output> python ~/github/mucho-galfit/parallel/mksbatchgroups.py --help
usage: mksbatchgroups.py [-h] [--wavelength WAVELENGTH] [--testsample] [--submit]

Program to create bash script to run galfit in parallel. This uses the array option in slurm so that the processes are associated with the same process id,
rather than submitting a bunch of individual jobs. The script can be submitted by setting the --submit flag.

optional arguments:
  -h, --help            show this help message and exit
  --wavelength WAVELENGTH
                        Wavelength of images to analyze
  --testsample          Set this option to submit a script with a test sample of 10 galaxies to slurm. Default is false. You can check output
                        JOB_{scriptid}.sh. If everything looks good, then add submit flag.
  --submit              Set this option to submit the script to slurm. Default is false. You can check output JOB_{scriptid}.sh. If everything looks good,
                     then add submit flag.
```

To run
```
python ~/github/mucho-galfit/parallel/mkbatchgroup.py --wavelength W1 --testsample
```

This creates a slurm script to run `run1galfitgroup.py` on all the targets in "PrimaryDirs.txt".



```
python ~/github/mucho-galfit/parallel/mksbatchgroups.py --wavelength W1 --testsample --submit
```

Check output from the test sample:
```
ls -lth job.out.*
```

Remove the output before starting the full sample
```
rm job.out*
```

# Run on the full sample

```
python ~/github/mucho-galfit/parallel/mksbatchgroups.py --wavelength W1 --submit
```

Organize log files after the jobs are complete.
```
mkdir W1-jobs
mv job.out* W1-jobs/.
```
### Timing Information

| Wavelength | Start Time | End Time |
|----|----|--|
|W1 | 9:12 PM | 9:20 PM  |
|W2 |  | |
|W3 | 9:22 | |
|W4 || |
|g|| |
|r | | |




