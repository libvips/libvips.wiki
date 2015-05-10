These are just some quick notes linking to the most popular bindings, please add more. The [projects using libvips](https://github.com/jcupitt/libvips/wiki/Projects-using-libvips) page lists libvips users other than language bindings. The libvips manual has [a chapter on how to write bindings](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/binding.html).

### C/C++

libvips includes a [C API](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/using-from-c.html) based on GObject. 

There's a separate [C++ API](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/using-from-cpp.html) made as a thin layer over the C API. It adds useful features like automatic reference counting and operator overloads.

The old vips7 C and C++ are also still supported. 

### Command-line

libvips includes a [command-line interface](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/using-cli.html). You can also use [nip2](https://github.com/jcupitt/nip2) from the command-line, which can be useful.

### Go

[vips](https://github.com/DAddYE/vips) is very similar to sharp, but for the Go language.

[bimg](https://github.com/h2non/bimg) is a sharp-like binding for Go

### Javascript

[sharp](https://github.com/lovell/sharp) is a libvips binding for node.js specialising in image resizing. It doesn't expose the whole of vips: it aims to be a good tool for one job.

### Python

libvips includes a a nice, very high-level [python2 and python3 interface](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/using-from-python.html). The vips8 test suite uses this binding, so it should work well.

### Ruby

There are two vips8 Ruby bindings, [one based on gir_ffi](https://github.com/jcupitt/gir_ffi-vips) and [one based on gobject-introspection](https://github.com/jcupitt/ruby-vips8), but sadly both currently have severe problems.

Until they are fixed, [ruby-vips](https://rubygems.org/gems/ruby-vips) is a complete, reliable, leak-free binding written by hand and based on vips7.
