## Installing the maintained ubuntu/debian binary packages

You won't usually need to build VIPS from source on Ubuntu, just install the standard packages:

    sudo apt install libvips

If you also need the `vips` and `vipsthumbnail` command line tools:

    sudo apt install libvips-tools

If you will be doing C, C++ or python development, install the headers with:

    sudo apt install libvips-dev

## Building from source

You might need to build from source yourself to get a more recent version or for development of libvips itself. 

First, remove the system libvips if you ever installed it with apt before:

```
sudo apt-get remove libvips42
```

Install the build tools:

```
sudo apt install \
    build-essential \
    ninja-build \
    python3-pip \
    meson \
    bc \
    wget
```

Install the dependencies:

```
sudo apt install \
    libgtk2.0-dev \
    libfftw3-dev \
    libopenexr-dev \
    libgsf-1-dev \
    libglib2.0-dev \
    liborc-dev \
    libopenslide-dev \
    libmatio-dev \
    libwebp-dev \
    libjpeg-turbo8-dev \
    libexpat1-dev \
    libexif-dev \
    libtiff5-dev \
    libpng-dev \
    libarchive-dev \
    libcgif-dev \
    libjxl-dev \
    libcfitsio-dev \
    libpoppler-glib-dev \
    librsvg2-dev \
    libpango1.0-dev \
    libopenjp2-7-dev \
    liblcms2-dev \
    libimagequant-dev \
    libheif-dev \
    libuhd-dev \
    libraw-dev

```
libuhd seemed pretty heavy - maybe remove if you are not dealing with HDR. If you want to try SIMD code using highway download and install that from https://github.com/google/highway
There are various other nice options listed in the README.
Compile VIPS:

```
git clone https://github.com/libvips/libvips.git

cd libvips
meson setup build --libdir=lib --buildtype=release -Dintrospection=disabled
cd build
meson compile
meson test
sudo meson install
sudo ldconfig
```

## nip2 GUI

To build nip2 from a fresh install of Ubuntu you typically need:

	sudo apt install libgtk2.0-dev flex bison librsvg2-dev
        git clone https://github.com/libvips/nip2.git
        cd nip2
        ./autogen.sh
        ./configure
        make
        sudo make install

## nip4 - if you really need to build from source old-style - you need these packages:
    sudo apt install libgtk-4-dev libgsl-dev flex bison

Note that if you build libvips from source - the nip2 debian package may not work well with it (so build nip from src or use both as packages)

*tested on Ubuntu  22.04 24.04 26.04 and Pi OS Buster
on Ubuntu 24 you need to run "sudo ldconfig" after installing to reload the linker cache.
