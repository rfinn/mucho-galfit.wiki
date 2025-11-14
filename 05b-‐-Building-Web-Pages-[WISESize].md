# Build Web Pages

On draco, activate conda env and navigate to the directory with every galaxy subdirectory

```
conda activate wisesize
cd /mnt/astrophysics/wisesize/output_directory
```

* if PrimaryDirs.txt is not already in the directory,
```
ls -d OBJID????? > PrimaryDirs.txt
```

Then run the webpage builder using parallel

```
 parallel --eta python ~/github/mucho-galfit/build_galfit_webpages_ws.py --oneimage :::: PrimaryDirs.txt
```

For testing,

```
 python ~/github/mucho-galfit/build_galfit_webpages_ws.py --oneimage OBJID00000 --verbose
```

The output, by default, will go to the paramfile.dir html_outdir path (e.g., `/mnt/astrophysics/wisesize/wisesize_html/`)


# Build Index Page
cd `/mnt/astrophysics/wisesize/wisesize_html/` (or wherever the path is defined in paramfile.txt), then

```
python ~/github/mucho-galfit/build_galfit_index_ws.py
```

# For hosting locally:
* `cd /mnt/astrophysics/wisesize/`, then compress the directory using
```
tar -czvf wisesize_html.tar.gz wisesize_html
```
* go to desired local directory in terminal window
```
rsync -r draco:/mnt/astrophysics/wisesize/wisesize_html.tar.gz .
```
* unzip, cd to the directory, then type `open index.html`
* alternatively, upload to cPanel (herschelimages.ku.edu)