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