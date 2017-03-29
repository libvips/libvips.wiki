---
title: What's New in 7.12
permalink: /What's_New_in_7.12/
---

We have a detailed [VIPS ChangeLog](http://vips.svn.sourceforge.net/viewvc/vips/vips7/branches/vips-7.12/ChangeLog?view=markup) and [nip2 ChangeLog](http://vips.svn.sourceforge.net/viewvc/vips/nip2/branches/nip2-7.12/ChangeLog?view=markup), but in headline form:

New backwards and forwards-compatible VIPS fileformat : There's now a chunk of XML after the end of the pixel data which is used to hold extra stuff. The old `.desc` file system has gone. There's a [section in the manual about this](http://www.vips.ecs.soton.ac.uk/vips-7.12/doc/vips/html/vipsmanual/vipsmanualse2.html).

<!-- -->

New metadata API : You can attach metadata of any type to an image. Metadata is saved automatically in the XML block. Metadata is automatically and efficiently propagated as images are processed, allowing operations to communicate with each other. It's used, for example, by the image file read and write operations to propagate things like ICC profiles and EXIF tags. Again, the VIPS manual has a (brief) [section on this](http://www.vips.ecs.soton.ac.uk/vips-7.12/doc/vips/html/vipsmanual/vipsmanualse8.html#x14-430002.2.6).

<!-- -->

Speed ups : A new pixel buffer cache shares the results of computations between different parts of VIPS, we now use [liboil](http://liboil.freedesktop.org/wiki) where we can to get inner-loop speed ups. On complex computations this speeds us up by about a factor of two.

<!-- -->

SMP scaling : A simplified lock system improves SMP scaling. We've also added double-buffered image writes to overlap computation on file output. On a 32-CPU machine we're now 27 times faster, at least on the vips [Benchmarks](/Benchmarks "wikilink"). The previous stable version topped out at about a 10 times speed up with SMP.

<!-- -->

Lower memory use : A new mmap window cache shares file mappings and reduces vmem use, history buffers share and reuse image history metadata. On complex computations this can halve memory use.

<!-- -->

New file formats : We now have built-in support for Analyze7, OpenEXR and CSV images. New image display hints RGB16 and GREY16 make displaying 16-bit images more convenient.

<!-- -->

Python binding : We now have a Python binding over the existing C++ binding. The [libvips](/libvips "wikilink") page has a short example, or see [the section in the VIPS manual](http://www.vips.ecs.soton.ac.uk/vips-7.12/doc/vips/html/vipsmanual/vipsmanualse1.html). There's a page on the wiki with some [extra notes](/Python "wikilink").

<!-- -->

Minor VIPS stuff : EXIF support, better ICC profile support, better C++ binding, better command-line interface, various new operations (including regressions, image gravity, projections), many small improvements.

<!-- -->

Changes to nip : Much better support for large workspaces, better matrix widget (you can select sub-matrices), integrated plot widget, new command-line mode, background recalculation, better image save preferences, many small features, bugfixes and polishing.

