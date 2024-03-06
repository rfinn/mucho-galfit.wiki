# Setting up to run (first time)

* log in to grawp

```
module load gnu9
module load Python3
```
## Installing funpack

* download cfitsio-4.2.0 http://heasarc.gsfc.nasa.gov/FTP/software/fitsio/c/cfitsio-4.2.0.tar.gz
* untar in ~/software/ directory
* follow steps here https://heasarc.gsfc.nasa.gov/fitsio/fpack/

```
./configure
make
make fpack
make funpack
cp fpack /home/siena.edu/rfinn/bin/.
cp funpack /home/siena.edu/rfinn/bin/.

```

# Edit code on mac or linux laptop

* I have been using pycharm for this.
* I open the repository in pycharm, but I edit in xemacs.  Pycharm recognizes the updates and will indicate which files need to be committed.
* commit and push repository through pycharm (this gets around using tokens somehow...)

# Pull the repository on grawp

I usually open a second window for this, especially if I am editing the go and will need to pull repeatedly.
```
cd github/mucho-galfit
git pull
```

# Run a test galaxy

```
cd /mnt/astrophysics/rfinn/muchogalfit-output/
module load gnu9
module load Python3
python3 ~/github/mucho-galfit/parallel/run1galfit.py VFID0077 W3

```

# Create the input list of directories
NEVERMIND - I run this command in ```mksbatchfile.py```.
```
ls -d VFID???? > Dirs.txt
```

# Run in parallel on a subsample

```
rfinn@grawp:/mnt/astrophysics/rfinn/muchogalfit-output> python3 ~/github/mucho-galfit/parallel/mksbatchfile.py --help
usage: mksbatchfile.py [-h] [--wavelength WAVELENGTH] [--testsample] [--submit]

Program to create bash script to run galfit in parallel. This uses the array option in slurm so that the
processes are associated with the same process id, rather than submitting a bunch of individual jobs. The script
can be submitted by setting the --submit flag.

optional arguments:
  -h, --help            show this help message and exit
  --wavelength WAVELENGTH
                        Wavelength of images to analyze
  --testsample          Set this option to submit a script with a test sample of 10 galaxies to slurm. Default is
                        false. You can check output JOB_{scriptid}.sh. If everything looks good, then add submit
                        flag.
  --submit              Set this option to submit the script to slurm. Default is false. You can check output
                        JOB_{scriptid}.sh. If everything looks good, then add submit flag.
rfinn@grawp:/mnt/astrophysics/rfinn/muchogalfit-output> 

```

```
python3 ~/github/mucho-galfit/parallel/mksbatchfile.py --wavelength W3 --testsample

```

This should create JOB_VFIDall-W3.sh in /mnt/astrophysics/rfinn/muchogalfit-output.  Check the file to make sure it looks ok.

To submit the test sample:
```
python3 ~/github/mucho-galfit/parallel/mksbatchfile.py --wavelength W3 --testsample --submit
```

This will create a batch job and it will tell you the id.  


You can check on the process of the jobs using
```
squeue
```

And cancel the job if needed using
```
scancel
```

# Run the full sample
If the above tests work ok, then you can run the full sample with:
```
python3 ~/github/mucho-galfit/parallel/mksbatchfile.py --wavelength W3  --submit
```

Clean up the job files
```
mkdir job-W3
mv job.* job-W3/.
```
And then follow with other bandpasses.

# Timing Data
The following are estimates of the time it takes to run the full sample on grawp.

| Bandpass | Start Time | End Time | dt |
|----------|------------|----------|----|
| masks | 12:21 | <12:28| 8 min|
| W3 |12:33 |12:41 |  8 min |
| r | 12:47|  13:04| < 17 min |
| W1 |13:12 | 13:21| 9 min |
| W2 | 13:31| 13:40| 9 min |
| W4 |15:05 | 15:31| 26 min (other jobs were running) |
| g |15:42 |16:29 | 47 min (same as above)|
| z |16:31 | |
