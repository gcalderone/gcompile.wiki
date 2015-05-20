
The [Astrolib](http://idlastro.gsfc.nasa.gov/),
[Coyote](http://www.idlcoyote.com/documents/programs.php) and
[MPFIT](https://www.physics.wisc.edu/~craigm/idl/fitting.html)
libraries are among the most widely used ones.

Typically these routines are unpacked in directories accessible
through IDL_PATH.  The problems with this approach are:

* two (or more) versions of the same routine may be present in
  IDL_PATH, possibly leading to compatibility issues;

* the IDL namespace may get crowded with hundreds of potentially
  unused routine names;

* any eventual name conflict will be resolved by IDL in a not easily
  predictable way.


With **gcompile** you may solve this problems by using the provided
`make_*.pro` files.  The whole procedure is outlined below:

* download and unpack the three libraries and the `make_*.pro` files
  on your local filesystem. The three paths may be characterized by
  either the library versions, release dates, or any meaningful
  string), e.g.:

Library and `make_*` routines                                                |  Destination path                 
-----------------------------------------------------------------------------|------------------------------------
 [MPFIT package](https://www.physics.wisc.edu/~craigm/idl/down/mpfit.tar.gz) | `path/to/mpfit_myFavoriteVers`
 [Coyote package](http://idlastro.gsfc.nasa.gov/ftp/coyote_astron.tar.gz)    | `path/to/coyote_myFavoriteVers`
 [Astrolib package](http://idlastro.gsfc.nasa.gov/ftp/astron.tar.gz)         | `path/to/astrolib_myFavoriteVers`

None of these paths should compare in IDL_PATH.


* compile the packages as follows:

```IDL
gcompile, 'path/to/myIDL_Libraries/mpfit_myFavoriteVers/make_mpfit.pro'
gcompile, 'path/to/myIDL_Libraries/coyote_myFavoriteVers/make_coyote.pro'
gcompile, 'path/to/myIDL_Libraries/astrolib_myFavoriteVers/make_astrolib.pro'
```

The order of `gcompile` calls is important, since Astrolib depends on
both Coyote and MPFIT libraries.  If you change the order you will get
several `Attempt to call undefined procedure` messages.
