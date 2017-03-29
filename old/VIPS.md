---
title: VIPS
permalink: /VIPS/
---

__NOTOC__

What is it?
-----------

[thumb|200px|nip2-7.36](/Image:Nip2-7.36.png "wikilink")

VIPS is a free image processing system. It includes a range of filters, arithmetic operations, colour processing, histograms, and geometric transforms. It supports ten pixel formats, from 8-bit unsigned int to 128-bit complex. As well as the usual JPEG, TIFF, PNG, SVG, PDF, GIF and WebP images, it also supports scientific formats like FITS, OpenEXR, Matlab, Analyze, PFM, Radiance, OpenSlide and DICOM (via libMagick). Compared to similar libraries, VIPS is fast and does not need much memory, see the [Speed and Memory Use](/Speed_and_Memory_Use "wikilink") page.

It comes in two main parts: [libvips](/libvips "wikilink") is the image-processing library and [nip2](/nip2 "wikilink") is the graphical user-interface. [libvips](/libvips "wikilink") has a simple [GObject](https://developer.gnome.org/gobject/stable/)-based [API](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/index.html) and comes with interfaces for [C](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/using-from-c.html), [C++](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/using-from-cpp.html), [the command-line](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/using-cli.html) and [Python](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/using-from-python.html). Other bindings have been made, including [Ruby](http://rubygems.org/gems/ruby-vips), [Go](https://github.com/davidbyttow/govips) and [PHP](https://github.com/jcupitt/php-vips). [libvips](/libvips "wikilink") is used as an image processing engine by [sharp (on node.js)](https://www.npmjs.org/package/sharp), [bimg](https://github.com/h2non/bimg), [for Go](https://github.com/DAddYE/vips), [carrierwave-vips](https://github.com/eltiare/carrierwave-vips), [mediawiki](http://www.mediawiki.org/wiki/Extension:VipsScaler), [photoflow](https://github.com/aferrero2707/PhotoFlow) and others.

The official VIPS GUI, [nip2](/nip2 "wikilink"), aims to be about half-way between Photoshop and Excel. It is very bad at retouching photographs, but very handy for the many other imaging tasks that programs like Photoshop are used for.

Both work on Linux/Unix (with convenient packages for most popular distributions, see [links](/links "wikilink")), Windows XP and later and MacOS 10.2 and later.

License
-------

[libvips](/libvips "wikilink") is licensed under the LGPL and [nip2](/nip2 "wikilink") is licensed under the GPL, see <http://www.gnu.org>. This means you can use libvips in commercial or closed-source software, but that if you distribute a copy of libvips, you must offer a download of the libvips sources on your website somewhere, you need to tell your users that they are using something based in part on free software (perhaps a note in your help system), and if you directly modify the libvips sources in any way, you must release the source to your changes.

Download
--------

[Supported](/Supported "wikilink") : Download and install the current supported version for [Windows](http://www.vips.ecs.soton.ac.uk/supported/current/win32), [Build_on_OS_X](/Build_on_OS_X "wikilink") or as [source code](http://www.vips.ecs.soton.ac.uk/supported/current). Most Unix systems have vips available through their package manager. Homebrew, Fink, and Macports all have packages. See [What's New in 8.4](http://libvips.blogspot.co.uk/2016/09/whats-new-in-84.html) for an introduction to this version.
[Development](/Development "wikilink") : Read about and download the sources for the current development version.

VIPS aims for a six-month development cycle. See the [Development](/Development "wikilink") pages for notes on how to work on the code yourself.

Documentation
-------------

[libvips documentation](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/index.html) : It includes a detailed description of the whole API, tutorial sections on the command-line, C, C++ and Python interfaces, how to extend libvips and how to write your own binding.

<!-- -->

[Function list](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/libvips/func-list.html) : Every libvips operator in a big table you can search, handy for finding a function for a certain task.

<!-- -->

[The vips blog](http://libvips.blogspot.com/) : Has news about vips and posts about using the system.

<!-- -->

<https://github.com/jcupitt/libvips> and <https://github.com/jcupitt/nip2> : All of the sourcecode and the build systems.

If you need docs on the old vips7 API, see the [vips-7.24 docs area](http://www.vips.ecs.soton.ac.uk/supported/7.24/doc/html/).

Here are some quick guides to introduce [nip2](/nip2 "wikilink"), the VIPS GUI. These guides are part of the nip2 manual: click `Help` `/` `Contents` (or press F1) to view the guide while using the program.

[Quick interface tour](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/nipguide/nipguidese1.html) : Runs quickly though some easy stuff to show how the interface works.

<!-- -->

[Infrared reflectogram mosaic tour](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/nipguide/nipguidese2.html) : Explains how to use nip2 to build reflectogram mosaics.

<!-- -->

[Nerd tour](http://www.vips.ecs.soton.ac.uk/supported/current/doc/html/nipguide/nipguidese3.html) : Goes into some detail about the insides of nip2 and how to program your own widgets.

**Please report bugs, ask questions and log feature requests** on the [libvips issue tracker](https://github.com/jcupitt/libvips/issues) and the [nip2 issue tracker](https://github.com/jcupitt/nip2/issues).

There's a VIPS mailing list for announcements. Go to [this page](http://www.jiscmail.ac.uk/cgi-bin/webadmin?A0=vipsip) for subscription details and the list archive.

The [Contact](/Contact "wikilink") page has the names and addresses of the maintainers.

The [Examples](/Examples "wikilink") page summarises the example workspaces that come with nip2. Several of the [HOWTO](/HOWTO "wikilink") guides are worked examples.

Cite
----

[Martinez, K. and Cupitt, J. (2005) VIPS ― a highly tuned image processing software architecture. In Proceedings of IEEE International Conference on Image Processing 2, pp. 574-577, Genova.](http://eprints.ecs.soton.ac.uk/12371)

[Cupitt, J. and Martinez, K. (1996) VIPS: An image processing system for large images, Proc. SPIE, vol. 2663, pp. 19--28](http://eprints.soton.ac.uk/252227/1/vipsspie96a.pdf).

Other stuff
-----------

[Contact](/Contact "wikilink") : Maintainers and the mailing list.
[Links](/Links "wikilink") : Related sites, pages about VIPS, people who use VIPS.
[What's New in 8.4](http://libvips.blogspot.co.uk/2016/09/whats-new-in-84.html) : We've just released 8.4, a fancy new version. This page explains what's new in headline form.
[Hello World](/Hello_World "wikilink") : Minimal programs using VIPS, handy for testing4
[HOWTO](/HOWTO "wikilink") : Various HOWTO guides, including building on windows.
[History](/History "wikilink") : How VIPS came to be.
[libvips](/libvips "wikilink") : Quick introduction to the library.
[nip2](/nip2 "wikilink") : Quick overview of the graphical user interface.
[Benchmarks](/Benchmarks "wikilink") : Results from the vips `im_benchmark` command.

