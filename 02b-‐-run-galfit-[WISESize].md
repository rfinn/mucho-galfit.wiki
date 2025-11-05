# Overview
* All primary targets are handled the same way.
* The worker program is `run1galfitgroup_ws.py`.  

# Run on a test galaxy on draco
On draco
```
cd /mnt/astrophysics/wisesize/mg_output_wisesize/
```

```
conda activate wisesize
python ~/github/mucho-galfit/parallel/run1galfitgroup_ws.py OBJID16330 W3
```
# Run a set of test galaxies in parallel on draco

**NOTE: can skip this first step is PrimaryDirs.txt already exists from running setup_galfit_ws.py in parallel.**
* create PrimaryDirs.txt, which contains a list of each galaxy subdirectory in your test directory. e.g., 
```
cd /mnt/astrophysics/wisesize/output_directory
ls -d OBJID* > PrimaryDirs.txt
```
or
```
cd /mnt/astrophysics/wisesize/github/mucho-galfit/utils
python getprimarydirs.py
```
which will write and save PrimaryDirs.txt to output directory from paramfile.txt

* while in test directory, e.g. /mnt/astrophysics/wisesize/output_directory, run the following:
```
conda activate wisesize
```
  * For _r_-band
```
parallel --eta python ~/github/mucho-galfit/parallel/run1galfitgroup_ws.py {} r :::: PrimaryDirs.txt
```
  * For W1 and W3, 

```
parallel --eta python ~/github/mucho-galfit/parallel/run1galfitgroup_ws.py {} W1 :::: PrimaryDirs.txt
parallel --eta python ~/github/mucho-galfit/parallel/run1galfitgroup_ws.py {} W3 :::: PrimaryDirs.txt
```
  * if running with fixed _r_-band BA values (need r-band output tables first! see next section of wiki),

```
parallel --eta python ~/github/mucho-galfit/parallel/run1galfitgroup_ws.py {} W1 fixBA :::: PrimaryDirs.txt
parallel --eta python ~/github/mucho-galfit/parallel/run1galfitgroup_ws.py {} W3 fixBA :::: PrimaryDirs.txt
```








# Running galfit on a test sample on grawp


### Run a test script


On grawp, run this in the output directory that has a subfolder for each galaxy:

```
cd /mnt/astrophysics/wisesize/mg_output_wisesize
```

```
module load Python3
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
python ~/github/mucho-galfit/parallel/mksbatchgroup.py --wavelength W1 --testsample
```

This creates a slurm script to run `run1galfitgroup.py` on all the targets in "PrimaryDirs.txt".



```
python ~/github/mucho-galfit/parallel/mksbatchgroups.py --wavelength W1 --testsample --submit
```

**NOTE:**  when submitting a wavelength with 'W', the script will run galfit a second time while holding the BA and PA fixed at the r-band values.  So there is no need to run this again for fixing the BA and PA.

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

#### From 2025-Jun-11 (501 galaxy test on draco)

**r-band run without convolution only!**

| Wavelength | Start Time | End Time | Delta |
|----|----|--|--|
|W1 (free) | 10:56 AM |  10:58 AM | 2 min |
|W1 (fixed) | 11:07 AM |  11:09 AM | 2 min |
|W3 (free) | 11:00 AM| 11:02 AM| 2 min|
|W3 (fixed) | 11:09 AM| 11:11 AM| 2 min|
|r |10:53 AM | 10:54 AM | 1 min|