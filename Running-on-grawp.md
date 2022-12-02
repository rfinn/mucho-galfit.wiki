# Setting up to run (first time)

* log in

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

```
