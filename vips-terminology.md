# VIPS terminology

* Bands - the number of "channels" e.g. RGB is 3 bands. Remote sensing people coined this I think!
* Band Format - 8 16 32 etc bits per Band. So a typical RGB image is 8 bits and is [VIPS_FORMAT_UCHAR](https://libvips.github.io/libvips/API/current/VipsImage.html#VipsBandFormat)
* Band Interpretation - is it sRGB, CIELab etc? see: [Vipsinterpretation](https://libvips.github.io/libvips/API/current/VipsImage.html#VipsInterpretation)
* Operation - a function that operates on an image
* [Region](https://libvips.github.io/libvips/API/current/VipsRegion.html)- is the (rectangular) area of an image that a thread will operate on. Different from a fixed tile as each processing thread has access to the region it needs.