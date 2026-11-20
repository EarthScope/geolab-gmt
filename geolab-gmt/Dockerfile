# syntax=docker/dockerfile:1
# ──────────────────────────────────────────────────────────────
# Custom geolab-gmt -- built on pangeo/base-image
#
# GMT flavor of geolab-base: the same base image and environment,
# with GMT, PyGMT, and GDAL pinned (environment.yml), TauP, Java,
# and a Linux desktop (XFCE over VNC) that opens in a JupyterLab tab.
# Everything down to "geolab-gmt additions" below is geolab-base's
# Dockerfile, kept in sync with tools/sync_geolab_base.py.
#
# Files picked up automatically by the parent's ONBUILD machinery:
#   environment.yml  → conda env "notebook" installed from this
#   conda-lock.yml   → (optional, preferred) no-solve install
#   requirements.txt → pip packages installed into that env
#   apt.txt          → apt packages installed via apt-get
#   start            → entrypoint script (becomes /srv/start)
#
# Build:
#   docker build --platform linux/amd64 \
#   --build-arg IMAGE_TITLE=my-geolab-gmt-image \
#   --build-arg IMAGE_AUTHORS=you@university.edu \
#   --build-arg GEOLAB_VERSION=0.1.0 \
#   -t my-geolab-gmt-image .
# ──────────────────────────────────────────────────────────────
# Changing this tag is a major (breaking) change under semantic versioning.
FROM pangeo/base-image:04bb14b


ARG IMAGE_TITLE="geolab-gmt-image"      # default if user passes nothing
ARG IMAGE_AUTHORS="NoSpecifiedAuthors"  # default if user passes nothing
ARG GEOLAB_VERSION                      # no default; must be passed with --build-arg

RUN test -n "$GEOLAB_VERSION" || (echo "GEOLAB_VERSION must not be empty" >&2 && exit 1)

LABEL org.opencontainers.image.title="${IMAGE_TITLE}" \
      org.opencontainers.image.authors="${IMAGE_AUTHORS}" \
      org.opencontainers.image.version="${GEOLAB_VERSION}"

      # Set locations of PROJ/GDAL resource directories
ENV PROJ_DATA=/srv/conda/envs/notebook/share/proj \
    PROJ_LIB=/srv/conda/envs/notebook/share/proj \
    GDAL_DATA=/srv/conda/envs/notebook/share/gdal \
    GEOLAB_VERSION=${GEOLAB_VERSION}

# ── Security updates ──────────────────────────────────────────────
# The pinned pangeo base image only carries the security fixes that
# existed when it was built. These two steps pick up fixes published
# since (found with a Trivy scan of the built image).
#   - apt-get upgrade (as root): Ubuntu's published fixes, e.g.
#     OpenSSL, wget, gnutls, util-linux/mount, tar, gzip.
#   - The base conda install (/srv/conda) only holds build tooling
#     (conda, mamba); user code runs in /srv/conda/envs/notebook.
#     conda-lock, and the libraries only it uses (GitPython, dulwich,
#     virtualenv), are removed: the parent image's ONBUILD step has
#     already used it to install the environment, and the fixed
#     dulwich can't be installed alongside conda-lock 4.0.x. The rest
#     is pinned to fixed minimum versions, so the build fails if a
#     fix isn't available rather than silently keeping the old one.
USER root
RUN apt-get update > /dev/null \
    && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y --no-install-recommends \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
USER ${NB_USER}
RUN mamba remove -n base -y conda-lock gitpython dulwich virtualenv \
    && mamba install -n base -y \
        "certifi>=2026.10.19" "urllib3>=2.8.0" "cryptography>=50" \
        "msgpack-python>=1.2.1" "h2>=4.4.1" "hpack>=4.2.0" \
        "pip>=26.2.0" "setuptools>=83" \
    && mamba clean -yaf

# ── geolab-gmt additions ──────────────────────────────────────────
# GMT, PyGMT, GDAL, and the desktop launcher come from environment.yml
# (installed from conda-lock.yml), and the system packages (Java,
# man-db, the X server, XFCE, TigerVNC, noVNC, ...) from apt.txt. This
# adds the rest.
USER root
ENV NB_GID=100

# Java for TauP (openjdk-21-jre-headless, from apt.txt)
ENV JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
ENV PATH=$PATH:$JAVA_HOME/bin

# Set GMT_DATA_SERVER
ENV GMT_DATA_SERVER="oceania"

# unminimize to install man pages (man-db is in apt.txt). The ONBUILD
# apt step deletes the package lists, so fetch them again first.
RUN apt-get update -qq > /dev/null \
    && yes | unminimize \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Set GDAL_DRIVER_PATH as a real Docker ENV so it applies to every process
# (JupyterLab's CMD is not a login shell, so conda's own activate.d/gdal-activate.sh
# never runs for it and GDAL_DRIVER_PATH would otherwise be unset there)
ENV GDAL_DRIVER_PATH="/srv/conda/lib/gdalplugins:/srv/conda/envs/notebook/lib/gdalplugins"

RUN gdalinfo --formats | grep -q JP2OpenJPEG || (echo "JP2OpenJPEG driver missing" && exit 1)

# install taup
WORKDIR /opt
RUN wget -P /opt/ https://zenodo.org/records/16884103/files/TauP-3.1.0.zip \
    && unzip /opt/TauP-3.1.0.zip \
    && chmod +x /opt/TauP-3.1.0/bin/taup \
    && rm /opt/TauP-3.1.0.zip

# JupyterLab's CMD is not a login shell, so /etc/profile is never sourced for it
# (see GDAL_DRIVER_PATH above) -- PATH must be set as a real Docker ENV instead.
ENV PATH="${PATH}:/opt/TauP-3.1.0/bin"

# JupyterLab with Embedded VNC Desktop
# ====================================
# - VNC desktop accessible through JupyterLab
# - X server (Xvfb for virtual display)
# - Desktop applications (xterm, firefox, etc.)
# - jupyter-server-proxy and jupyter-remote-desktop-proxy (from
#   environment.yml) for the Desktop launcher button

# Prevent interactive prompts during package installation
ENV DEBIAN_FRONTEND=noninteractive \
    DISPLAY=:1 \
    VNC_PORT=5901 \
    RESOLUTION=1920x1080

# Install Firefox from Mozilla's apt repository. The desktop's other
# packages (X server, XFCE, TigerVNC, noVNC, fonts, ...) and Firefox's
# libraries are in apt.txt, but Firefox can't be: the parent image
# installs apt.txt before this Dockerfile adds Mozilla's repository,
# and Ubuntu's own firefox package only installs the snap, which
# doesn't run in a container.
# https://support.mozilla.org/en-US/kb/install-firefox-linux
RUN install -d -m 0755 /etc/apt/keyrings \
    && wget -q https://packages.mozilla.org/apt/repo-signing-key.gpg -O- | tee /etc/apt/keyrings/packages.mozilla.org.asc > /dev/null \
    && gpg -n -q --import --import-options import-show /etc/apt/keyrings/packages.mozilla.org.asc | awk '/pub/{getline; gsub(/^ +| +$/,""); if($0 == "35BAA0B33E9EB396F59CA838C0BA5CE6DC6315A3") print "\nThe key fingerprint matches ("$0").\n"; else print "\nVerification failed: the fingerprint ("$0") does not match the expected one.\n"}' \
    && echo "deb [signed-by=/etc/apt/keyrings/packages.mozilla.org.asc] https://packages.mozilla.org/apt mozilla main" | tee -a /etc/apt/sources.list.d/mozilla.list > /dev/null \
    && echo 'Package: *\nPin: origin packages.mozilla.org\nPin-Priority: 1000' | tee /etc/apt/preferences.d/mozilla \
    && apt-get update > /dev/null \
    && apt-get install -y --no-install-recommends firefox \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Create VNC directory for the notebook user
RUN mkdir -p /home/$NB_USER/.vnc && \
    chown -R $NB_USER:$NB_GID /home/$NB_USER

# Set VNC password (password: password)
RUN echo "password" | vncpasswd -f > /home/$NB_USER/.vnc/passwd && \
    chmod 600 /home/$NB_USER/.vnc/passwd && \
    chown $NB_USER:$NB_GID /home/$NB_USER/.vnc/passwd

# The desktop session script (XFCE; see the comment in it for why it
# calls /usr/bin/dbus-launch). It lives outside the home folder, so a
# persistent home in GeoLab can't hide it, and
# JUPYTER_REMOTE_DESKTOP_PROXY_XSTARTUP makes the JupyterLab Desktop
# launcher use it instead of ~/.vnc/xstartup or its own built-in one
# (which calls the conda environment's dbus-launch, and so stays black).
COPY --chmod=755 xstartup /usr/local/share/geolab-gmt/xstartup
ENV JUPYTER_REMOTE_DESKTOP_PROXY_XSTARTUP=/usr/local/share/geolab-gmt/xstartup

# X servers put their sockets in /tmp/.X11-unix, but only create it when
# they run as root, and the desktop's runs as the notebook user.
RUN mkdir -p /tmp/.X11-unix && chmod 1777 /tmp/.X11-unix

# Copy desktop startup script
COPY startup-desktop.sh /usr/local/bin/start-desktop.sh

# Create a wrapper script that jupyter-remote-desktop-proxy can call
COPY vnc-startup /usr/local/bin/vnc-startup

RUN chmod +x /usr/local/bin/vnc-startup

# Copy manual launcher script for terminal use
COPY launch-desktop /usr/local/bin/launch-desktop

RUN chmod +x /usr/local/bin/launch-desktop

# Fix all permissions. This also hands back anything the root steps
# above left in ~/.cache (they run with HOME=/home/${NB_USER}).
RUN chown -R $NB_USER:$NB_GID /home/$NB_USER

# Switch back to notebook user
USER $NB_USER

# Expose JupyterLab and VNC ports
EXPOSE 8888 5901 6080

# Set working directory
WORKDIR /home/$NB_USER

# ── Tests ─────────────────────────────────────────────────────────
# Test the finished image as the last build step, so a package that
# installed but doesn't load, or a tool that doesn't work, fails the
# build instead of shipping. This also catches a failed conda-lock
# install, which the parent image's ONBUILD step doesn't fail on.
# test_notebook.py is the pytest version of test_notebook.ipynb, and
# the parent's ONBUILD step copied it to ${HOME} with the rest of this
# folder. To run it on a built image:
#   docker run --rm <image> python -m pytest -p no:cacheprovider -ra test_notebook.py
# The tests run in a throwaway home and working directory, deleted
# afterwards whether they pass or not: pytest creates __pycache__ next
# to the test file, and the packages under test create config/cache
# dirs in $HOME on first use (~/.gmt, ~/.config/matplotlib, ...), none
# of which belong in the image.
RUN test_home=$(mktemp -d) \
    && cp "${HOME}/test_notebook.py" "${test_home}/" \
    && cd "${test_home}" \
    && HOME="${test_home}" MPLBACKEND=Agg PYTHONDONTWRITEBYTECODE=1 \
       python -m pytest -p no:cacheprovider -ra test_notebook.py; \
    status=$?; cd / && rm -rf "${test_home}"; exit ${status}

# Default command for standalone use. JupyterHub spawning passes
# its own command (jupyterhub-singleuser), which start respects.
CMD ["jupyter", "lab", "--ip=0.0.0.0", "--no-browser"]
