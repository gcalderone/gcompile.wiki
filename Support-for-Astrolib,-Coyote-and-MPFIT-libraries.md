
The [Astrolib](http://idlastro.gsfc.nasa.gov/),
[Coyote](http://www.idlcoyote.com/documents/programs.php) and
[MPFIT](https://www.physics.wisc.edu/~craigm/idl/fitting.html)
libraries are among the most widely used IDL libraries.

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

* download and unpack the three libraries on your local filesystem. 
  The destination paths may be characterized by
  either the library versions, release dates, or any meaningful
  string), e.g.:

Library and `make_*` routines                                                |  Destination path                 
-----------------------------------------------------------------------------|------------------------------------
 [MPFIT package](https://www.physics.wisc.edu/~craigm/idl/down/mpfit.tar.gz) | `path/to/mpfit_myFavoriteVers`
 [Coyote package](http://idlastro.gsfc.nasa.gov/ftp/coyote_astron.tar.gz)    | `path/to/coyote_myFavoriteVers`
 [Astrolib package](http://idlastro.gsfc.nasa.gov/ftp/astron.tar.gz)         | `path/to/astrolib_myFavoriteVers`

None of these paths should compare in IDL_PATH.

* copy the `make_*.pro` files provided in the **gcompile** installation directory in the corresponding Astrolib, Coyote and MPFIT directories.


* compile the packages as follows:

```IDL
gcompile, 'path/to/mpfit_myFavoriteVers/make_mpfit.pro'
gcompile, 'path/to/coyote_myFavoriteVers/make_coyote.pro'
gcompile, 'path/to/astrolib_myFavoriteVers/make_astrolib.pro'
```

The order of `gcompile` calls is important, since Astrolib depends on
both Coyote and MPFIT libraries.  If you change the order you will get
several `Attempt to call undefined procedure` messages.

***

Say you wish to compare the results from two different versions of the `mpfit` function in the MPFIT library.  You may prepare two packages in two separate paths: `mpfit_myFavoriteVers` and `mpfit_AnotherVers`, and run the code:

```IDL
gcompile, 'path/to/mpfit_myFavoriteVers/make_mpfit.pro'

result1 = MPFIT(...)

gcompile, /clear ;;allow recompilation of MPFIT package
gcompile, 'path/to/mpfit_AnotherVers/make_mpfit.pro'

result2 = MPFIT(...)

(compare results...)
```


