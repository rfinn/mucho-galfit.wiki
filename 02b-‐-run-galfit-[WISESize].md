# Overview
* All primary targets are handled the same way.
* The worker program is `run1galfitgroup.py`.  

# Run on a test galaxy on draco
On draco
```
cd /mnt/astrophysics/wisesize/mg_output_wisesize/
```

```
conda activate wisesize
python ~/github/mucho-galfit/parallel/run1galfitgroup.py OBJID16330 W3
```
# Run a set of test galaxies in parallel on draco

* create PrimaryDirs.txt, which contains a list of each galaxy subdirectory in your test directory. e.g., 
```
cd /mnt/astrophysics/wisesize/mg_output_wisesize_testsample
ls -d OBJID* > PrimaryDirs.txt
```
* change path_to_image parameter in ~/github/mucho-galfit/paramfile.txt. e.g., 
  * path_to_images        mg_output_wisesize_testsample/        #output path to image dirs for each galaxy, starting from main_dir

* cd to /mnt/astrophysics/wisesize/mg_output_wisesize_testsample, then run the following:
```
conda activate wisesize
```
  * For _r_-band
```
parallel --eta python run1galfitgroup_ws.py {} r :::: PrimaryDirs.txt
```
  * For W1 and W3, 

```
parallel --eta python run1galfitgroup_ws.py {} W1 :::: PrimaryDirs.txt
parallel --eta python run1galfitgroup_ws.py {} W3 :::: PrimaryDirs.txt
```
  * if running with fixed _r_-band BA values (need r-band output tables first! see next section of wiki),

```
parallel --eta python run1galfitgroup_ws.py {} W1 fixBA :::: PrimaryDirs.txt
parallel --eta python run1galfitgroup_ws.py {} W3 fixBA :::: PrimaryDirs.txt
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

doh! forgot to clean up job.out files between W3 and r, so these will be a bit of a mess...
### Timing Information

#### From 2024-Mar-05

| Wavelength | Start Time | End Time | Delta |
|----|----|--|--|
|W1 | 9:12 PM | 9:20 PM  | 8 min |
|W2 |  | | |
|W3 | 9:22 PM| 9:29 PM| 7 min|
|W4 || | |
|g|| | |
|r |9:30 PM | | |

#### From 2024-Jun-04

This is running with free and fixed BA, so should take twice as long.

| Wavelength | Start Time | End Time | Delta |
|----|----|--|--|
|W1 | 11:17 AM |  11:37 AM | 20 min |
|W3 | 11:39 AM| 11:59 AM| 20 min|
|r |N/A | | |