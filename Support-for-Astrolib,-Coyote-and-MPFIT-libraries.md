The [Astrolib](http://idlastro.gsfc.nasa.gov/),
[Coyote](http://www.idlcoyote.com/documents/programs.php) and
[MPFIT](https://www.physics.wisc.edu/~craigm/idl/fitting.html)
libraries are among the most widely used IDL libraries.

Typically these routines are unpacked in directories accessible through IDL_PATH.  The problems with this approach are:

* two (or more) versions of the same routine may be present in IDL_PATH, possibly leading to compatibility issues;

* the IDL namespace may get crowded with hundreds of potentially unused routine names;

* any eventual name conflict will be resolved by IDL in a not easily predictable way.


With **gcompile** you may solve this problems by using the provided `gcompile_*.pro` files in the `examples` subirectory.  The whole procedure is outlined below:

* download and unpack the three libraries on your local filesystem.  The destination paths may be characterized by either the library versions, release dates, or any meaningful string, e.g.:

Library and `gcompile_*` routines                                            |  Destination path                 
-----------------------------------------------------------------------------|--------------------------------------
 [MPFIT package](https://www.physics.wisc.edu/~craigm/idl/down/mpfit.tar.gz) | `path/to/mpfit_myFavoriteVersion`
 [Coyote package](http://idlastro.gsfc.nasa.gov/ftp/coyote_astron.tar.gz)    | `path/to/coyote_myFavoriteVersion`
 [Astrolib package](http://idlastro.gsfc.nasa.gov/ftp/astron.tar.gz)         | `path/to/astrolib_myFavoriteVersion`

None of these paths should be listed in `IDL_PATH`.

* copy the provided `examples/gcompile_*.pro` files in the same path as `gcompile.pro`

* compile the packages as follows:

```IDL
gcompile_mpfit   , 'path/to/mpfit_myFavoriteVersion'
gcompile_coyote  , 'path/to/coyote_myFavoriteVersion'
gcompile_astrolib, 'path/to/astrolib_myFavoriteVersion'
```

The order of `gcompile` calls is important, since Astrolib depends on both Coyote and MPFIT libraries.  If you change the order you will get several `Attempt to call undefined procedure` messages.

***

If you want to compare the results from two different versions of, say, the `mpfit` function you may prepare two packages in two separate paths: `mpfit_myFavoriteVersion` and `mpfit_AnotherVersion`, and run the code:

```IDL
gcompile_mpfit   , 'path/to/mpfit_myFavoriteVersion'
result1 = MPFIT(...)

gcompile_mpfit   , 'path/to/mpfit_AnotherVersion'
result2 = MPFIT(...)

(compare results...)
```


