---
title: GREYCstoration
permalink: /GREYCstoration/
---

### The GREYCstoration noise removal algorithm

[GREYCstoration](http://www.greyc.ensicaen.fr/~dtschump/greycstoration) is a popular noise filter. You'll find it in nip2 as Filter / GREYCstoration. The default parameter settings are suitable for noise reduction in photographs. See the GREYC website for instructions on tuning the parameters for other tasks.

[400px](/Image:Denoise-screenshot.jpg "wikilink")

The VIPS version of the filter is based on v2.5.2 of the filter. It can do noise removal, resizing and masking on 8-bit, 16-bit and float images with any number of bands. It uses the VIPS threading system, rather than the GREYC one, and is about 30% faster if you have several processors.

You can also use it from the command-line with:

`vips im_greyc `

or

`vips im_greyc_mask`

Or from C++/Python as:

`VImage fred ("sample.jpg");`
`fred.greyc (... your parameters);`

### Samples

Click to enlarge.

[210px](/Image:Greyc-ir.png "wikilink")

[210px](/Image:Greyc-sample.png "wikilink")

[210px](/Image:Greyc-sample2.png "wikilink")