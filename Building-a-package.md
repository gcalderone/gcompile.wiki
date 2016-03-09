An *IDL package* is a self-consistent collection of IDL source code files aimed to a specific purpose.  Here, *self-consistent* means that a call to `RESOLVE_ALL` after the package has been compiled will run without errors, i.e. all dependencies are satisfied.

Such an IDL package can be easily prepared and built using **gcompile** according to the following procedure:

 * collect all necessary `.pro` files under the same path and run the `gcompile_makepkg` script (on a UNIX-like OS with Perl) as follows:
     `gcompile_makepkg PACKAGE_NAME /path/to/the/package`

   This will create a new file named `gcompile_PACKAGE_NAME.pro` (in the current working directory) with all the necessary calls to `gcompile` to build the entire package.  This file should be stored in the same path as `gcompile.pro` and be reachable through the `IDL_PATH` system variable.  You may modify this file to perform further operations (e.g. package state initializations, etc...).  Note that routines handled by **gcompile** should not use the `@` syntax and `RESOLVE_ROUTINE` since the dependencies are likely not reachable through `IDL_PATH`.


 * build the package by calling:
     `gcompile_PACKAGE_NAME, '/path/to/the/package'`

   This will compile all the files in the package, even if the `.pro` files are not in the paths listed in `IDL_PATH`.


Note that the `gcompile_makepkg` script currently runs only on Linux.