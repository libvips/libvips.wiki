Documentation and examples for libvips, and the Python binding in particular is pretty sparse/arcane. Hopefully this will help.

The Python lib is SWIG'd from the C API: http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/index.html


Including the library:

```python
from vipsCC import *
```

Load an image:

```python
im = VImage.VImage('example.jpg')
```
Get image dimensions:

```python
x = im.Xsize()
y = im.Ysize()
```

Extracting/cropping a 500x400px image area 200px to the left and 100px down:

```python
x_offset = 200
y_offset = 100
width = 500
height = 400
tile = im.extract_area(x_offset, y_offset, width, height)
```

Basic image scaling:

```python
target_width = 1024
target_height = 768
scaleX = float(target_width)/im.Xsize()
scaleY = float(target_height)/im.Ysize()
im = im.affine(scaleX, 0, 0, scaleY, 0, 0, 0, 0, target_width, target_height)
```

To set the image quality of a JPEG, append :[0-100] to the filename.

```python
im.write('example.jpg:95')
```

See also:
* [Development and use of the VIPS image processing system](http://libvips.blogspot.com/2011/05/image-annotation-with-libvips-and.html)
* [VIPS Wiki: Python Examples](http://www.vips.ecs.soton.ac.uk/index.php?title=Python_Examples)
* [Tutorial for common image adjustments?](https://github.com/jcupitt/libvips/issues/59)
* [EXQUIRES Image Comparison](http://pydoc.net/Python/exquires/0.9.9/exquires.compare/)

There's a lot more examples for the Ruby libs, they may be useful:
* [ruby-vips Examples](https://github.com/jcupitt/ruby-vips/wiki/Examples)
* [watermarking with ruby-vips](http://libvips.blogspot.com/2013/07/watermarking-with-ruby-vips.html)