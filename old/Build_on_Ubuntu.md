---
title: Build on Ubuntu
permalink: /Build_on_Ubuntu/
---

Although you can just do `apt-get` `install` `vips` on Ubuntu, sometimes you need a development version. A fresh install of Ubuntu does not have a lot of development packages installed. This will install the packages you need to build from source (tested on 14.x and 15.04):

``` bash
 sudo apt-get install build-essential  libxml2-dev libfftw3-dev \
libmagickwand-dev libopenexr-dev liborc-0.4-0 gobject-introspection libgsf-1-dev

If this fails you probably have an old Ubuntu (pre 14.04) and may need more:

 sudo apt-get install build-essential  libxml2-dev libfftw3-dev  \
  gettext libgtk2.0-dev python-dev liblcms1-dev liboil-dev \
  libmagickwand-dev libopenexr-dev libcfitsio3-dev gobject-introspection flex bison
```

for a stable source build get the latest tarball, unpack it, ./configure make install and you're done!

and for a full build from the git sources:

``` bash
 sudo apt-get install automake libtool swig gtk-doc-tools libglib2.0-dev git
```

now you can build vips:

``` bash
#(if it's the git sources first do ./bootstrap.sh)
./configure
make
sudo make install
```

Now you need to set up your environment or the things in `/usr/local` won't be found This can be added to the end of your .bashrc in your home area:

``` bash
export VIPSHOME=/usr/local
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$VIPSHOME/lib
export PATH=$PATH:$VIPSHOME/bin
export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:$VIPSHOME/lib/pkgconfig
export MANPATH=$MANPATH:$VIPSHOME/man
export PYTHONPATH=$VIPSHOME/lib/python2.7/site-packages
```

If it is your own machine and you want to generally include /usr/local installs do this:

append `include` `/usr/local/lib` to /etc/ld.so.conf then run `sudo` `ldconfig`.

check the version of python you're using - the above 2.7 is for Ubuntu 11.x and above

To build nip2 from a fresh install of Ubuntu you typically need:

``` bash
 sudo apt-get install gtk+-dev
```

*tested on Ubuntu 10.04/10 and 11.04, 12.10, 14.04 15.x 16.04*