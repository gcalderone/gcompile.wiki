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
`IDL_PATH` will simply contains the IDL default system libraries and 
the **gcompile** directory.
