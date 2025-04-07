# Gather outputs for each filter 

Run this from draco! 

* navigate to `/mnt/astrophysics/wisesize/mg_output_wisesize`, then run:

```
python ~/github/mucho-galfit/gather_all_output_params_ws.py r > r_failures
```
```
python ~/github/mucho-galfit/gather_all_output_params_ws.py W3 > W3_failures
```
```
python ~/github/mucho-galfit/gather_all_output_params_ws.py W1 > W1_failures
```

# Gather outputs for WISE filters when holding BA and PA fixed at the r-band values

```
python ~/github/mucho-galfit/gather_all_output_params_ws.py W1 1 > W1_fixedBA_failures
```
```
python ~/github/mucho-galfit/gather_all_output_params_ws.py W3 1 > W3_fixedBA_failures
```