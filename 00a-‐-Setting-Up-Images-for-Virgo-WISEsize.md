# Overview

* Made a script `setup_galfit.py` that will create a directory for each `PRIMARY` galaxy and funpack the images into this directory.
* The output directory is /mnt/astrophysics/muchogalfit-output/

### To test
```
 parallel --eta python ~/github/mucho-galfit/setup_galfit.py ::: {0..1}
```

### To run on the full virgo sample:
```
 parallel --eta python ~/github/mucho-galfit/setup_galfit.py ::: {0..6779}
```

### Timing Results

```
ETA: 0s Left: 0 AVG: 0.11s  local:0/6780/100%/0.1s `
```

