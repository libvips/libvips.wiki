You won't usually need to build on Ubuntu, just use the standard package:

	sudo apt-get install libvips

If you do need to build yourself, perhaps to get a more recent version or for
development, read on.

Get any packages you may have missing:

	sudo apt-get install build-essential  libxml2-dev libfftw3-dev \
		libmagickwand-dev libopenexr-dev liborc-0.4-0 \
		gobject-introspection libgsf-1-dev \
		libglib2.0-dev 

If this fails you probably have an old Ubuntu (pre 14.04) and may need more:

	sudo apt-get install build-essential  libxml2-dev libfftw3-dev  \
		gettext libgtk2.0-dev python-dev liblcms1-dev liboil-dev \
		libmagickwand-dev libopenexr-dev libcfitsio3-dev \
		gobject-introspection 

Get the latest [tarball](http://www.vips.ecs.soton.ac.uk/supported/current/),
unpack it, ./configure make install and you're done!

For a full build from the git sources, you need more packages:

	sudo apt-get install automake libtool swig gtk-doc-tools 

now you can build vips:

	./autogen.sh
	make
	sudo make install

Now you need to set up your environment or the things in `/usr/local`
won't be found This can be added to the end of your `.bashrc` in your home area:

	export VIPSHOME=/usr/local
	export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$VIPSHOME/lib
	export PATH=$PATH:$VIPSHOME/bin
	export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:$VIPSHOME/lib/pkgconfig
	export MANPATH=$MANPATH:$VIPSHOME/man
	export PYTHONPATH=$VIPSHOME/lib/python2.7/site-packages

To build nip2 from a fresh install of Ubuntu you typically need:

	sudo apt-get install gtk+-dev flex bison

*tested on Ubuntu 10.04/10 and 11.04, 12.10, 14.04 15.x 16.04*, 17.04
