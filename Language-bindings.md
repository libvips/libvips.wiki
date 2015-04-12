These are just some quick notes linking to the most popular bindings, please add more. The [projects using libvips](https://github.com/jcupitt/libvips/wiki/Projects-using-libvips) page lists libvips users other than language bindings.

# Complete vips8 bindings

vips8 uses gobject-introspection, so as long as your language has a thing for interfacing with g-o-i, you should be able use vips very simply. The API you get with g-o-i is rather ugly, but it's simple to build a nice API on top with a few utility functions. vips8 comes with a nice, very high-level [python2 and python3 binding done in this way](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/using-from-python.html). The vips8 test suite uses this binding, so it should work well.

vips8 also includes comes with complete bindings for [C](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/using-from-c.html), [C++](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/using-from-cpp.html), and the [command-line](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/using-cli.html). 

There are two Ruby bindings, both with severe memory leaks due to problems with the binding framework they use, [one based on gir_ffi](https://github.com/jcupitt/gir_ffi-vips) and [one based on gobject-introspection](https://github.com/jcupitt/ruby-vips8). Hopefully one of these two will turn into something reliable.

[nip2 has a full vips8 binding](https://github.com/jcupitt/nip2) as well, also using gobject-introspection.

# Partial bindings

[sharp](https://github.com/lovell/sharp) is a libvips binding for node.js specialising in image resizing. It doesn't expose the whole of vips: it aims to be a good tool for one job.

[vips](https://github.com/DAddYE/vips) is very similar to sharp, but for the Go language.

[bimg](https://github.com/h2non/bimg) is a sharp-like binding for Go, still in beta.

# Complete vips7 bindings

[ruby-vips](https://rubygems.org/gems/ruby-vips) is a complete, reliable, leak-free binding written by hand and based on vips7. The vips8 ones above should be even better, once they work, but for now this is the best thing for Ruby.

vips8 still includes the vips7 C, C++ and Python bindings. 

