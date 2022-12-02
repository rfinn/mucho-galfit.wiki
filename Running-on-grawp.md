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
