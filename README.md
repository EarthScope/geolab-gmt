# geolab-gmt

`geolab-gmt` is an image for [EarthScope's GeoLab JupyterHub](https://www.earthscope.org/data/geolab/) for working with the [Generic Mapping Tools (GMT)](https://www.generic-mapping-tools.org/): JupyterLab with GMT and PyGMT, plus a full Linux desktop that opens in a JupyterLab tab, for GMT workflows and graphical applications that need one.

More details on GeoLab can be found in the [GeoLab documentation](https://docs.earthscope.org/geolab).

## What's in the image

It has the same environment as EarthScope's `geolab-base` image: EarthScope tools (`earthscope-sdk`, `earthscope-cli`), geophysics (ObsPy, DASCore, ObsPlus), geospatial (Cartopy, GeoPandas), arrays and data (NumPy, xarray, pandas, Dask), cloud storage (boto3, s3fs), visualization, and JupyterLab. On top of that:

| Category | What's added |
| --- | --- |
| GMT | GMT 6.6.0, PyGMT 0.19, and GDAL 3.12 (with the JPEG 2000 driver), from conda-forge; GMT's coastline and border data (GSHHG, DCW); `GMT_DATA_SERVER` set to `oceania` |
| Seismology | [TauP](https://www.seis.sc.edu/taup/) 3.1.0 (seismic travel times), with Java 21 |
| Desktop | An XFCE desktop over VNC (TigerVNC, noVNC), opened from a **Desktop** launcher in JupyterLab (`jupyter-remote-desktop-proxy`) |
| Desktop applications | Firefox, gedit, xterm and the XFCE terminal, a file manager, X11 apps |
| Command-line | nano, man pages (the image is unminimized), xdg-utils |

## Using the desktop

In JupyterLab, click the **Desktop** icon in the Launcher, or go to `/desktop/` on the JupyterLab server, or run `launch-desktop` in a terminal. If asked for a VNC password, it's `password`.

To open a desktop application from a JupyterLab terminal or notebook, set `DISPLAY=:1` first, e.g. `DISPLAY=:1 firefox &`. `desktop-demo.ipynb` (in the home folder) shows how, including Matplotlib plots in desktop windows. `README.md` (also in the home folder) covers using the desktop and troubleshooting it.

## Using the image

This image isn't published to a public registry yet. Build it yourself (below) and push it to a registry you can use from GeoLab (Docker Hub, GitHub Container Registry, or AWS ECR).

To run it in GeoLab, start your server from [earthscope.org/data/geolab](https://www.earthscope.org/data/geolab/), choose **Other** under **Environment**, and enter your image reference in the **Custom image** field.

## How the image is built

Like `geolab-base` and `geolab-gpu`, this image is built on a Pangeo image (`pangeo/base-image`). The Pangeo image does most of the work automatically: when the build starts, it copies the `geolab-gmt/` folder into the image's home folder and installs, in order:

| File | Installed with |
| --- | --- |
| `apt.txt` | `apt-get` |
| `conda-lock.yml` (generated from `environment.yml`) | `conda-lock install`, the exact versions in the lock file, with no solving |
| `requirements.txt` | `pip` |

The `Dockerfile` then adds what those files can't: security updates (the same as `geolab-base`'s), man pages, TauP, Firefox, the desktop configuration, and a final step that tests the image with pytest.

`apt.txt`, `environment.yml`, `requirements.txt`, and the `Dockerfile` are copies of `geolab-base`'s, with GMT's changes added:

- `environment.yml` pins `gmt=6.6.0`, `pygmt=0.19`, `gdal=3.12`, and `jupyter-server-proxy=4.4.0` in place, and adds `jupyter-remote-desktop-proxy` at the end. Like `geolab-gpu`, it also pins `aiobotocore=2.25.1`, the version `earthscope-sdk` needs (see the comment there), so the pip step doesn't replace conda packages.
- `apt.txt` adds Java (11 and 21), gedit, man-db, xdg-utils, libsqlite3, and the desktop's packages (the X server, XFCE, TigerVNC, noVNC, fonts, and Firefox's libraries) at the end. Firefox itself is installed in the `Dockerfile`: it comes from Mozilla's apt repository, which isn't set up yet when `apt.txt` is installed, and Ubuntu's own `firefox` package only installs the snap, which doesn't run in a container.
- The `Dockerfile` keeps `geolab-base`'s steps unchanged, and adds everything GMT needs in one block, under `geolab-gmt additions`.
- `requirements.txt` pins `jupyterlab-topbar-stop-server==0.3.0` (`geolab-base` leaves it unpinned, so its version would change from build to build).

## Building the image

With [Docker](https://www.docker.com/products/docker-desktop/) installed:

```shell
cd geolab-gmt
docker build --platform linux/amd64 --build-arg GEOLAB_VERSION=0.1.0 --tag geolab-gmt:0.1.0 .
```

`--platform linux/amd64` is required: `conda-lock.yml` is only solved for `linux-64`. `GEOLAB_VERSION` is required too; it's recorded in the image's labels and `GEOLAB_VERSION` environment variable. On Apple Silicon the build runs under emulation and takes a long time.

The build fails if GDAL's JPEG 2000 driver is missing, or if any test fails: its last step runs `test_notebook.py` with pytest. That's the pytest version of `test_notebook.ipynb`, with the same checks under the same labels: it imports and exercises every package, checks the command-line tools, renders a real GMT coastline map and a PyGMT figure, computes a TauP travel time, round-trips a JPEG 2000 file, and starts the Desktop launcher's XFCE session on a virtual display. Both are in the image's home folder. To run the tests on a built image:

```shell
docker run --rm geolab-gmt:0.1.0 python -m pytest -p no:cacheprovider -ra test_notebook.py
```

Or open the notebook in JupyterLab and run all cells to see the results as a table. The notebook runs the same checks: they're listed once, in `CHECKS` (packages and command-line tools, by notebook section) and `FUNCTIONAL` (the checks that do real work) in `test_notebook.py`, and the notebook runs them through `test_helpers.py`. To add a check, add it to one of those lists, and both the build and the notebook test it.

To run the image locally:

```shell
docker run --rm -p 8888:8888 geolab-gmt:0.1.0
```

Then open the `http://127.0.0.1:8888/lab?token=...` URL it prints in a browser.

## Changing packages

| To change | Edit |
| --- | --- |
| A conda package | `geolab-gmt/environment.yml`, then regenerate `conda-lock.yml` (below) |
| A pip package | `geolab-gmt/requirements.txt` |
| An apt package | `geolab-gmt/apt.txt` (one package per line; no comments or blank lines) |

Put GMT-only additions at the end of each file (in `environment.yml`, under `# --- geolab-gmt additions ---`), so syncing with `geolab-base` can tell them apart from its own.

### Regenerate conda-lock.yml

The build installs the exact package versions in `conda-lock.yml`, not `environment.yml`, so after any change to `environment.yml`, regenerate the lock file with [conda-lock](https://conda.github.io/conda-lock/) (`pip install conda-lock==4.0.2`, the version the current lock file was made with):

```shell
cd geolab-gmt
conda-lock lock -f environment.yml -p linux-64 --virtual-package-spec virtual-packages.yml --lockfile conda-lock.yml
```

`virtual-packages.yml` tells conda-lock the build target's glibc version (Ubuntu 24.04's), so it picks packages that run on the image's Ubuntu.

## Keeping in sync with geolab-base

`geolab-base` is developed in [EarthScope/GeoLab](https://github.com/EarthScope/GeoLab) (`geolab-base/`). `tools/geolab-base-ref` records the commit this repository was last synced with. To pick up what's changed in `geolab-base` since then:

```shell
git -C ../GeoLab fetch
python3 tools/sync_geolab_base.py --lock
```

The script applies `geolab-base`'s changes to `Dockerfile`, `apt.txt`, `environment.yml`, and `requirements.txt` with a three-way merge, so GMT's changes are kept. Where both sides added lines at the same place, both are kept, `geolab-base`'s first. Where both changed the same lines, the file is left with conflict markers to resolve by hand. `--base-repo` points it at a clone of EarthScope/GeoLab (default: `../GeoLab`), and `--ref` at the commit to sync to (default: `origin/main`).

`--lock` regenerates `conda-lock.yml` if `environment.yml` changed (needs `conda-lock`). Without `--lock`, or after resolving conflicts in `environment.yml`, regenerate it yourself (see [Regenerate conda-lock.yml](#regenerate-conda-lockyml)).

`.github/workflows/sync-geolab-base.yml` runs the same script every Monday (and on demand from the Actions tab), regenerates `conda-lock.yml` if needed, and opens a pull request from the `sync/geolab-base` branch. If there are conflicts, the pull request is a draft with the conflict markers in it. It only runs once this repository is on GitHub, and the pull request step needs **Allow GitHub Actions to create and approve pull requests** (Settings > Actions > General).

## Repository layout

| Path | What it is |
| --- | --- |
| `geolab-gmt/` | The image: `Dockerfile`, `apt.txt`, `environment.yml`, `conda-lock.yml`, `virtual-packages.yml`, `requirements.txt`, `start`, the desktop setup (`xstartup`, `startup-desktop.sh`, `vnc-startup`, `launch-desktop`), the tests (`test_notebook.py`, `test_helpers.py`, `test_notebook.ipynb`), `desktop-demo.ipynb`, and the desktop guide (`README.md`). The whole folder is copied into the image's home folder. |
| `tools/sync_geolab_base.py` | Applies `geolab-base` changes to the files above. |
| `tools/geolab-base-ref` | The EarthScope/GeoLab commit last synced with. |
| `.github/workflows/sync-geolab-base.yml` | Runs the sync weekly and opens a pull request. |
| `.gitlab-ci.yml` | EarthScope's CI configuration for building and publishing the image. |
| `.github/CODEOWNERS` | Who reviews changes. |
