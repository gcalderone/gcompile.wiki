An *IDL package* is a self-consistent collection of IDL source code files aimed to a specific purpose.  Here, *self-consistent* means that a call to `RESOLVE_ALL` after the package has been compiled will run without errors, i.e. all dependencies are satisfied.

An IDL package can be easily prepared using the `gcompile_makepkg` Perl script:

 * collect all necessary `.pro` files under the same path and run the `gcompile_makepkg` script (on a UNIX-like OS with Perl) as follows:
```
   gcompile_makepkg PACKAGE_NAME /path/to/the/package
```
  This will create a new file named `gcompile_PACKAGE_NAME.pro` (in the current working directory) with all the necessary calls to `gcompile` to build the entire package.  You may modify this file to perform further operations (e.g. package state initializations, etc...).  Note that The `/path/to/the/package` may not be listed in the `IDL_PATH` environment variable: the compilation task will be handled by **gcompile** instead of IDL.

 * copy the `gcompile_PACKAGE_NAME.pro` file in a directory listed in the IDL_PATH environment variable and call:
```IDL
  gcompile_PACKAGE_NAME, '/path/to/the/package'`
```

* Alternatively you may copy `gcompile_PACKAGE_NAME.pro` in the `/path/to/the/package` directory and call `gcompile_PACKAGE_NAME` without any argument. In this case `gcompile_PACKAGE_NAME.pro` should be explicitly compiled using either the .COMPILE command or the "@" syntax.



Note that routines handled by **gcompile** should not use the `@` syntax and `RESOLVE_ROUTINE` since the dependencies are likely not reachable through `IDL_PATH`.

The `gcompile_makepkg` Perl script currently runs only on Linux.