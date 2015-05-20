Welcome to the **gcompile** wiki!
=================================

**gcompile** is a runtime compiler for the IDL programming language.

The `gcompile` procedure provides a runtime replacement for the IDL 
built in command `.COMPILE`, i.e. you may compile an IDL source file 
at runtime as follows:

```IDL
gcompile, '/path/to/myProc.pro'
```

Also, you may compile and initialize an *IDL software package*
(i.e. a self consistent collection of IDL routines) as follows:

```IDL
gcompile, /package, '/path/to/myPackage/make_myPackage.pro'
```

The `gcompile` procedure store a list of already compiled 
routines in order to avoid unnecessary recompilation.  To clear
this list (and honour subsequent compilation requests):

```IDL
gcompile, /clear
```


The ultimate goal of **gcompile** is to list the source code 
dependencies at the beginning of your *main* program, or in
an IDL initialization procedure, instead of using the `IDL_PATH`
 system variable.

***

The purpose of `gcompile` is actually the same as 
[FILE_COMPILE](https://www.physics.wisc.edu/~craigm/idl/down/file_compile.pro) by Craig Markwardt, the main difference being the error handling.



Author: Giorgio Calderone

E-mail: giorgio.calderone@gmail.com

***

