I usually install libvips to a prefix in my home directory, like this:

```bash
./configure --prefix=/home/john/vips
make 
make install
```

now set these environment variables in your .bashrc:

```bash
export VIPSHOME=/home/john/vips
export PATH=$VIPSHOME/bin:$PATH
export LD_LIBRARY_PATH=$VIPSHOME/lib:$LD_LIBRARY_PATH
export PKG_CONFIG_PATH=$VIPSHOME/lib/pkgconfig:$PKG_CONFIG_PATH
```

Then if you ever want wipe it and try again:

```bash
rm -rf ~/vips
```

no uninstalling to do, and you can be certain everything has been nuked. 

You can actually go a step further. I have this in my .bashrc:

```
add_tree () {
  tree=$1
  export PATH=$tree/bin:"${PATH}"
  export MANPATH=$tree/share/man:"${MANPATH}"
  export LD_LIBRARY_PATH=$tree/lib:"${LD_LIBRARY_PATH}"
  export PKG_CONFIG_PATH=$tree/lib/pkgconfig:"${PKG_CONFIG_PATH}"
  export PYTHONPATH=$tree/lib/python2.7/site-packages:"${PYTHONPATH}"
}
```

This defines a function which prepends a directory to all the standard environment variables. Now after that you can put:

```bash
export VIPSHOME=$HOME/vips
# export VIPSHOME=$HOME/vips-7.30

add_tree /usr/local
add_tree $VIPSHOME
```

and it's very easy to switch between different vips versions for testing. 