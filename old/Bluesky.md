---
title: Bluesky
permalink: /Bluesky/
---

About vips-8.0
--------------

**update**: this code has been abandoned. The new plan is to take chunks of it and merge back in to trunk. You can find the sources for as far as it got here:

[`http://vips.svn.sourceforge.net/viewvc/vips/vips7/branches/vips-8.0/`](http://vips.svn.sourceforge.net/viewvc/vips/vips7/branches/vips-8.0/)

This is a rewrite of VIPS in an attempt to get it on to a more modern foundation. It's been on hold while we've been trying to get 7.12 done. Perhaps work will restart now that's finally out of the door.

We've rewritten iofuncs, the VIPS core, on top of [GObject](http://developer.gnome.org/doc/API/2.0/gobject). This is an object model for C in the style of Java or Objective-C (single inheritance of objects, multiple inheritance of interfaces, introspection). It has useful facilities for event handling and a large class of utility and portability functions.

We've implemented a couple of operations on top of the GObject iofuncs as tests. Because of the greater code sharing that the OO framework gives us these have (so far) been smaller than their old vips-7.x equivalents. For example, vipscast.c is 329 lines to im_clip.c's 512, and vipsadd.c is 182 lines to im_add.c's 318.

There's a new C API on top of this. This has several major improvements over the old vips-7.x API: memory management is now largely automatic, all operation calls are indirect (so vips can provide a lot more assistance), error handling is much better (we'll finally get full thread-safe i18n), and vips operations now support optional arguments (which should make the API much easier to extend). Best of all, most of the C API is now automatically generated from GObject introspection.

We've implemented almost all of the nice features of vips-7.x. So, as before, we have: unlimited image size, fully demand-driven evaluation, automatic threading on SMP machines, pluggable operations, extensible object metadata, etc.

Sample code:

    #include <vips/vips.h>

    int
    main (int argc, char **argv)
    {
      VipsImage *in;
      VipsImage *out;
      GError *error = NULL;

      vips_init (&argc, &argv, NULL);

      // open for read
      if (!(in = vips_image_new ("r", "/home/john/pics/babe.v", &error, NULL))
        {
          printf ("unable to open input: %s\n", error->message);
          return (1);
        }

      // open for write
      if (!(out = vips_image_new ("w", "fred.v", &error, NULL)))
        {
          printf ("unable to open output: %s\n", error->message);
          return (1);
        }

      // add in to itself, write to out
      if (!vips_call ("VipsAdd", &error, out, in, in, NULL))
        {
          printf ("unable to add: %s\n", error->message);
          return (1);
        }

      g_object_unref (G_OBJECT (in));
      g_object_unref (G_OBJECT (out));

      return (0);
    }

Extra optional arguments can be added as a NULL-terminated list of name-value pairs at the end of most vips calls. For example:

    if (!vips_call ("VipsAdd", &error, out, in, in,
                    "optional-argument-1", 12.2,
                    "another-optional-argument", "poop",
                    NULL))
      {
        printf ("unable to add: %s\n", error->message);
        exit (1);
      }

Current class hierarchy (incomplete, names subject to change, etc.):

    VipsObject
      VipsImage
      VipsThreadgroup
      VipsRegion
      VipsGenerator
        VipsGeneratorPtop
        VipsGeneratorCopy
      VipsOperation
        VipsCopySet
        VipsConversion
          VipsCast
          VipsCopySwap
        VipsArithmetic
          VipsBinary
            VipsAdd
          VipsUnary
            VipsCos

Finally, there's a largely automatically generated [Python](http://python.org) binding on top of the C API. The program above in Python is:

    #!/usr/bin/python

    import vips

    a = vips.Image ("r", "/home/john/pics/babe.v")
    b = vips.Image ("w", "fred.v")

    vips.call ("VipsAdd", b, a, a)

The Python layer has some extra convenience functions, so you could also write:

    #!/usr/bin/python

    import vips

    a = vips.Image ("r", "/home/john/pics/babe.v")
    b = a + a;
    b.write ("fred.v")

SVN
---

The development tree is held in SVN on Sourceforge. The [SVN HOWTO](/SVN "wikilink") has a step-by-step guide to getting access.

Source snapshots
----------------

We upload snapshots of the development tree roughly once per month when the thing's in a stable-ish state. Go to the [bluesky download page](http://www.vips.ecs.soton.ac.uk/vips-8.0) and grab the most recent vips-7.99.x.tar.gz.