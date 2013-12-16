Documentation and examples for libvips, and the Python binding in particular is pretty sparse/arcane. Hopefully this will help.

The Python lib is SWIG'd from the [vips7 C++ API](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/vipsmanual/vipsmanualch1.html#x5-40001). The [vips8 C API](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/index.html) is very close, it might be helpful. The [Python page on the main vips wiki](http://www.vips.ecs.soton.ac.uk/index.php?title=Python) has some more links and notes. 

Including the library:


## Loading libvips

```python
from vipsCC import *
```

You can control concurrency (threads) via an environment variable. To set this easily in Python:

```python
import os
os.environ['IM_CONCURRENCY'] = '1'
```

## Basic File I/O

Load an image:

```python
im = VImage.VImage('example.jpg')
```

Load a jpeg w/ libjpeg's built in (very fast) scaling. This makes the image 2x smaller:

```python
im = VImage.VImage('example.jpg:2')
```

Sequential mode increases CPU but greatly decreases memory usage:

```python
im = VImage.VImage('example.jpg:,,seq')
```

You can use it in combination with libjpeg scaling:

```python
im = VImage.VImage('example.jpg:2,,seq')
```

To set the image quality of a JPEG, append :[0-100] to the filename.

```python
im.write('example.jpg:95')
```

## Image Info

Get image dimensions:

```python
x = im.Xsize()
y = im.Ysize()
```

## Cropping

Extracting/cropping a 500x400px image area 200px to the left and 100px down:

```python
x_offset = 200
y_offset = 100
width = 500
height = 400
tile = im.extract_area(x_offset, y_offset, width, height)
```

## Resizing

Basic image scaling:

```python
target_width = 1024
target_height = 768
scaleX = float(target_width)/im.Xsize()
scaleY = float(target_height)/im.Ysize()
im = im.affine(scaleX, 0, 0, scaleY, 0, 0,
               0, 0, target_width, target_height)
```

## Image Rotation

Rotate -90 degrees (CCW):
```python
height = im.Xsize()
width = im.Ysize()
im = im.affine(0, 1, -1, 0, 0, 0,
               0, -width, height, width)
```

Rotate 90 degrees (CW):
```python
height = im.Xsize()
width = im.Ysize()
im = im.affine(0, -1, 1, 0, 0, 0,
               -height, 0, height, width)
```

Rotate 180 degrees (Upside Down):
```python
height = im.Xsize()
width = im.Ysize()
im = im.affine(-1, 0, 0, -1, 0, 0,
               -width, -height, width, height)
```

## More Resources

See also:
* [Development and use of the VIPS image processing system](http://libvips.blogspot.com/2011/05/image-annotation-with-libvips-and.html)
* [Image annotation with libvips and Python](http://libvips.blogspot.co.uk/2011/05/image-annotation-with-libvips-and.html)
* [VIPS Wiki: Python Examples](http://www.vips.ecs.soton.ac.uk/index.php?title=Python_Examples)
* [Tutorial for common image adjustments?](https://github.com/jcupitt/libvips/issues/59)
* [EXQUIRES Image Comparison](http://pydoc.net/Python/exquires/0.9.9/exquires.compare/)
* https://github.com/jcupitt/libvips/issues/89 - sample code for resizing, testing

There's a lot more examples for the Ruby libs, they may be useful:
* [ruby-vips Examples](https://github.com/jcupitt/ruby-vips/wiki/Examples)
* [watermarking with ruby-vips](http://libvips.blogspot.com/2013/07/watermarking-with-ruby-vips.html)