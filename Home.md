Welcome to the **gcompile** wiki!
=================================

**gcompile** is a runtime compiler for the IDL programming language.

The `gcompile` procedure provides a runtime replacement for the IDL 
built in command `.COMPILE`, i.e. it lets you compile an IDL source
file at runtime as follows:

```IDL
gcompile, '/path/to/myProc.pro'
```

The ultimate goal of **gcompile** is to list the IDL code dependencies in the code itself, rather than using the `IDL_PATH` system variable.

The advantages of this approach are:

 * avoid changing the `IDL_PATH` system variable to include new libraries/routines;

 * compile exactly the routines needed by your code, avoiding incompatibilities among various copies potentially present in IDL_PATH;

 * work with monolithic package libraries, characterized by their path, ensuring reproducibility of results;

 * ensure all packages dependencies are satisfied.

If all the user routines are handled through **gcompile**, the `IDL_PATH` variable will contains only the paths to the IDL default system libraries and to the path of the `gcompile.pro` file.

***

The purpose of `gcompile` is actually very similar to [`file_compile`](https://www.physics.wisc.edu/~craigm/idl/down/file_compile.pro) by Craig Markwardt.  The differences between `gcompile` and `file_compile` are as follows:

* `gcompile` issues an error when compilation fails, while `file_compile` handles the errors through keywords;

* `gcompile` allows compilation of several source files at once (with the `/hold` keyword);

* `gcompile` is deployed with the `gcompile_makepkg`, a Perl script allowing to automatically generate the IDL code to build an [*IDL package*](https://github.com/gcalderone/gcompile/wiki/Building-a-package)
