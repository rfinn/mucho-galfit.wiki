# Gather output for each filter

Run this from draco `/mnt/astrophysics/muchogalfit-output`

```
python ~/github/mucho-galfit/gather_all_output_params.py r > r_failures
```


# Gather output for WISE filters when holding BA and PA fixed at the r-band values

```
python ~/github/mucho-galfit/gather_all_output_params.py W1 1 > W1_fixedBA_failures
```

Didn't note how long this takes, but it's fairly quick to run on draco.  Maybe < 2 min.
```
python ~/github/mucho-galfit/gather_all_output_params.py W3 1 > W3_fixedBA_failures
```

Started at 12:43 PM, ended at 12:44 PM.

  