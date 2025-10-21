# Build Web Pages

On draco, activate conda env and navigate to the directory with every galaxy subdirectory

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
 parallel --eta python ~/github/mucho-galfit/build_galfit_webpages_ws.py --oneimage :::: PrimaryDirs.txt
```

For testing,

```
 parallel --eta python ~/github/mucho-galfit/build_galfit_webpages_ws.py --oneimage OBJID00000 --verbose :::: PrimaryDirs.txt
```

The output, by default, will go to the paramfile.dir html_outdir path (e.g., `/mnt/astrophysics/wisesize/wisesize_html/`)


# Build Index Page
cd `/mnt/astrophysics/wisesize/wisesize_html/` (or wherever the path is defined in paramfile.txt), then

```
python ~/github/mucho-galfit/build_galfit_index_ws.py
```

# For hosting locally:
* go to desired local directory in terminal window
```
rsync -r draco:/mnt/astrophysics/wisesize/wisesize_html .
```
* cd to the directory, then type `open index.html`