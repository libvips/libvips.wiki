VIPS has its roots in the early days of Image Processing C libraries. It used ideas from software from 1987/8 and was seriously developed since the VASARI projhect started in July 1989.

I found an old guidelines document I wrote in 1990 which had the following tips we were guided by:
> avoid floating point arithmetic, eg by scaling: (1024 * value)/1024
>avoid	many small inner loops, unroll" if possible

>avoid calling small subroutines in inner loops because of overheads

>use	good optimiser when compiling!

>use pointers not 2D arrays (slow on some CPUs)

>use	optimised special cases

>use	one disk for input one for output

>use	a good algorithm!

