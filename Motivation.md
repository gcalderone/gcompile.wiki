The ultimate goal of **gcompile** is to list the source code 
dependencies at the beginning of your *main* program, or in
an IDL initialization procedure, instead of using the `IDL_PATH`
 system variable.

The advantages of this approach are:

 * avoid changing the `IDL_PATH` system variable to include new
   routines;

 * compile exactly the routines needed by your code, avoiding
   incompatibilities among various copies eventually present in
   IDL_PATH;

 * work with monolithic package libraries, characterized by their
   path, ensuring reproducibility of results;

 * ensure all packages dependencies are satisfied.

If all the user routines are handled through **gcompile**, the
`IDL_PATH` will contains only the IDL default system libraries and 
the **gcompile** directory.

***

The purpose of `gcompile` is actually very similar to
[`file_compile`](https://www.physics.wisc.edu/~craigm/idl/down/file_compile.pro) 
by Craig Markwardt.  The improvements provided by `gcompile` are:

* it issues an error when compilation fails;

* with the `/package` keyword it runs the *package initialization procedure*, passing the absolute path
  to package location, and the package optional keywords;
 
* it avoids recompilation of already compiled routines.
