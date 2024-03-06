# Overview

John Moustakas creates "group" images for galaxies that are located near each other on the sky.  These need to be handled differently in galfit.  Basically, we run galfit simultaneously on all of the Virgo Filament Survey galaxies that are contained within the FOV.

# Identify Groups

program `getgalaxygroups.py` identifies the galaxies that are in a group.  This has to be run after `run1galfit.py` because it is looking for directories that have no output files.  It then looks to see if there is a `{GALAXY}_GROUP` folder.  If there is, then this is a primary group member.  If not, it is in another group.

The program saves the file

**TODO:** This should be redone to use JM's photometry table.  Specifically, the `PARENT` extension identifies if the galaxy is in a group.  For example:

```
(GROUP_MULT > 1) && GROUP_PRIMARY
```
would select all the primary group members.  You could then construct the directory name using:

```
{GALAXY}_GROUP
```

# Running galfit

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


### Test script






Run this in the output directory that has a subfolder for each galaxy:

```
cd /mnt/astrophysics/rfinn/muchogalfit-output
```

Then run `mkbatchgroups.py`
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

This creates a slurm script to run `run1galfitgroup.py` on all the targets in "groupPrimaryVFID.txt".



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
# TESTING

On linux laptop, I am testing in `~/research/Virgo/muchogalfit/group_mask`.

```
conda activate havirgo
```
# UNDER CONSTRUCTION

JM's phot file has a list of the parent image for each galaxy, so we could figure out in a smart way which are part of groups.

I have done some code development, but there are still TODOs, and I need to document what we did!