Welcome to the **gcompile** wiki!
=================================

**gcompile** is a runtime compiler for the IDL programming language.

The `gcompile` procedure provides a runtime replacement for the IDL 
built in command `.COMPILE`, i.e. it lets you compile an IDL source
file at runtime as follows:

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

***

Author: Giorgio Calderone

E-mail: giorgio.calderone@gmail.com

***

