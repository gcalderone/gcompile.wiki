A *package* is a self-consistent collection of IDL source code files, where *self-consistency* means that 
a call to `RESOLVE_ALL` will run without errors.

To build a package collect all necessary `.pro` files under the same path and implement the *package initialization procedure*, i.e.  a procedure playing the role of a `Makefile` for the package.  The *package initialization procedure* must:

 * be defined in a file with the same name as the procedure;

 * accept one string argument (containing the absolute path where the
   package is stored);

Optionally, the procedure may accept keywords passed through the
`EXTRA=` mechanism;


An example for a package named *myPackage* is given below:

```IDL
  PRO make_myPackage, path, KEYWORD1=kw1, etc...
     ...
     ;;Compile all routines in the package:
     gcompile_file, path + 'myProc1.pro'
     gcompile_file, path + 'myFunc1.pro'           & FORWARD_FUNCTION myFunc1
     gcompile_file, path + 'subdir/myProc3.pro'
     ...

     ;;Initialize package status, e.g. by saving the path and the
     ;;keywords given in input
     myPath = path
     myKw11 = kw1
     ...
  END
```

This routine will be saved in a file called `make_mypackage.pro`, located in the package top level directory.

In order to use *myPackage* you may simply call:

```IDL
gcompile, 'path/to/myPackage/make_myPackage.pro' $
          [,  KEYWORD1= [, ...]]
```

This line may appear anywhere, e.g. in an IDL initialization routine
or directly in your *main* code.  

Routines handled by **gcompile** should not use the `@` syntax and
`RESOLVE_ROUTINE` since the dependencies are likely not reachable through `IDL_PATH`.


***

The **gcompile** package provides the `gcompile_makepkg` script to automatically prepare a *package initialization procedure*.  The procedure is outlined below:

* collect all files related to the package in a single directory (subdirectories are allowed), e.g. `/path/to/myPackage`;

* the `gcompile_makepkg script is located in the same directory as the `gcompile.pro` routine, e.g. `/path/to/gcompile`.  In a terminal run the commands:
```
cd `/path/to/myPackage`
perl /path/to/gcompile/gcompile_makepkg myPackage
```
where `myPackage` is the package name.  The file `make_mypackage.pro` will be created;

* in you *main* source code type:
```IDL
gcompile, /package, '/path/to/myPackage/make_mypackage'
```



Currently the `gcompile_makepkg` script runs only on Linux.