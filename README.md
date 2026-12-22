# British Isles explorer

Web page for exploring the AIMBA British Isles ensemble forecast files (one NetCDF file per model
and wave, `<model>_wave<NN>_british_isles.nc`). The files of waves 1 and 2 are on Zenodo:
<https://doi.org/10.5281/zenodo.25497621>. The files are read directly from a folder on your
own computer, in the browser, using [h5wasm](https://github.com/usnistgov/h5wasm) (HDF5 compiled
to WebAssembly). Nothing is uploaded: the page reads only the parts of each file it needs.

**Use:** open the page, press *Choose folder…* or *Choose files…* (or drag them onto the page) and
pick the folder with the files, e.g. as downloaded from Zenodo (one flat folder, or wave subfolders),
or some of the files. The files found are listed as a table of models × waves with a tick box per
file, wave and model; *Show selected* shows the ticked ones (e.g. only wave 2, or without ERA5).
Several waves of a model are shown as one series in time order. Then choose a grid point or a region (with area mean, sum
or standard deviation), a variable and a lead time. All initial times are shown as a time series,
one colour per model, as all members or as an ensemble summary. *Export CSV* downloads the
plotted data.

Needs a current browser (Chrome, Edge, Firefox, Safari) with internet access for the map tiles
and the libraries (Leaflet, Plotly, h5wasm). A new variable or lead time takes a few seconds to
read; repeated selections are cached.

`prototype/` is the first speed test of in-browser reading.
