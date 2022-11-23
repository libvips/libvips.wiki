## Installing the maintained ubuntu/debian binary packages

You won't usually need to build VIPS from source on Ubuntu, just install the standard packages:

    sudo apt install libvips

If you also need the `vips` and `vipsthumbnail` command line tools:

    sudo apt install libvips-tools

If you will be doing C, C++ or python development, install the headers with:

    sudo apt install libvips-dev

## Building from source

You might need to build from source yourself to get a more recent version or for development of libvips itself. 

First, remove the system libvips:

```
sudo apt-get remove libvips42
```

Add the PPA for `libcgif-dev`, per https://github.com/lovell/cgif-packaging

```
sudo add-apt-repository ppa:lovell/cgif
sudo apt-get update
sudo apt-get install libcgif-dev
```

Install the dependencies:

```
sudo apt install \
    build-essential \
    libfftw3-dev \
    libmagickwand-dev \
    libopenexr-dev \
    libgsf-1-dev \
    libglib2.0-dev \
    liborc-0.4-dev \
    libopenslide-dev \
    libmatio-dev \
    libwebp-dev \
    libjpeg-turbo8-dev \
    libexpat1-dev \
    libexif-dev \
    libtiff5-dev \
    libcfitsio-dev \
    libpoppler-glib-dev \
    librsvg2-dev \
    libpango1.0-dev \
    libopenjp2-7-dev \
    libimagequant-dev \
    libgirepository1.0-dev \
```

Install a modern version of meson:

```
sudo apt-get install python3-pip
sudo pip3 install meson
```

Compile VIPS:

```
wget https://github.com/libvips/libvips/releases/download/v8.13.3/vips-8.13.3.tar.gz
tar xf vips-8.13.3.tar.gz
cd vips-8.13.3
meson setup build-dir --prefix=/usr/local --libdir=lib --buildtype=release
cd build-dir
meson compile
meson test
sudo meson install
```

## nip2 GUI

To build nip2 from a fresh install of Ubuntu you typically need:

	sudo apt install libgtk2.0-dev flex bison
        git clone https://github.com/libvips/nip2.git
        cd nip2
        ./autogen.sh
        ./configure
        make
        sudo make install

Note that if you build libvips from source - the nip2 debian package may not work well with it (so build nip from src or use both as packages)

*tested on Ubuntu 16.04, 18.04, 20.04, 21.04 22.04 and Pi OS Buster
