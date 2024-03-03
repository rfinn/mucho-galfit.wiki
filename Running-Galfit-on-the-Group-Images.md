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




Run `makesbatchgroups.py`

Run this in the output directory that has a subfolder for each galaxy.
  `/mnt/astrophysics/rfinn/muchogalfit-output`.

This creates a slurm script to run `run1galfitgroup.py` on all the targets in "groupPrimaryVFID.txt".

Run on r-band data first so that it can make the masks from these images.  The masks will be reprojected on the WISE footprint when running on WISE afterwards.
```
python ~/github/mucho-galfit/parallel/mksbatchgroups.py --wavelength r --testsample --submit
```


# TESTING

On linux laptop, I am testing in `~/research/Virgo/muchogalfit/group_mask`.

```
conda activate havirgo
```
# UNDER CONSTRUCTION

JM's phot file has a list of the parent image for each galaxy, so we could figure out in a smart way which are part of groups.

I have done some code development, but there are still TODOs, and I need to document what we did!