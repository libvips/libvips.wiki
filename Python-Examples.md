Documentation and examples for libvips, and the Python binding in particular is pretty sparse/arcane. Hopefully this will help.

The Python lib is SWIG'd from the C API: http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/index.html


Including the library:

```python
from vipsCC import *
```

Basic image scaling:

```python
scaleX = 1024.0/im.Xsize()
scaleY = 768.0/im.Ysize()
im = im.affine(scaleX, 0, 0, scaleY, 0, 0, 0, 0, 768, 1024)
```

To set the image quality of a JPEG, append :[0-100] to the filename.

```python
im.write('example.jpg:95')
```

See also:
* [Development and use of the VIPS image processing system](http://libvips.blogspot.com/2011/05/image-annotation-with-libvips-and.html)
* [VIPS Wiki: Python Examples](http://www.vips.ecs.soton.ac.uk/index.php?title=Python_Examples)
* [Tutorial for common image adjustments?](https://github.com/jcupitt/libvips/issues/59)