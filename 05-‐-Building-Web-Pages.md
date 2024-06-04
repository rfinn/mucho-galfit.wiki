# Build Web Pages

On draco,

```
conda activate virgo
cd /mnt/astrophysics/muchogalfit-output
ls -d VFID???? > vfids.txt
```

Then run the webpage builder using parallel

```
 parallel --eta python ~/github/mucho-galfit/build_galfit_webpages.py --oneimage :::: vfids.txt
```

This will make the output in `/data-pool/Halpha/html_dev/galfit`

### Timing Information

```
ETA
```

# Build Index Page
```
cd /data-pool/Halpha/html_dev/galfit
python ~/github/mucho-galfit/build_galfit_index.py
```

# Sync to web

```
cd /data-pool/Halpha/html_dev
rsync -avz galfit fitsxfr.siena.edu:/var/www/html/fits/virgo/.
```