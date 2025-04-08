# Build Web Pages

On draco,

```
conda activate wisesize
cd /mnt/astrophysics/wisesize/mg_output_wisesize
```

* if PrimaryDirs.txt is not already in the directory,
```
ls -d OBJID????? > PrimaryDirs.txt
```

Then run the webpage builder using parallel

```
 parallel --eta python ~/github/mucho-galfit/build_galfit_webpages_ws.py --oneimage :::: PrimayDirs.txt
```

For testing,

```
 parallel --eta python ~/github/mucho-galfit/build_galfit_webpages_ws.py --oneimage --verbose :::: PrimayDirs.txt
```

This will make the output in `/mnt/astrophysics/wisesize/wisesize_html/`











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