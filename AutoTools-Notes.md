# AutoTools

Random notes on the process of setting up and using AutoTools for the Mighty EBIC Codebase

_pkg-config_ should be installed (random error was occurring when it was not)

sudo apt-get install tree - very useful for recursively viewing directory trees

1. Setup your directory structure (using Tree to view)
2. Include a configure.ac in each DIR that can act independently (for us mighty_dma and mighty_pru)

```````     # -*- Autoconf -*-```````
     ```````AC_PREREQ([2.69])```````
     ```````AC_INIT([mighty_dma], [1.0])```````
     ```````AM_INIT_AUTOMAKE([-Wall -Werror foreign])```````
     ```````LT_PREREQ([2.2])```````
     ```````LT_INIT([dlopen])```````
     ```````AC_CONFIG_MACRO_DIR([m4])```````
     ```````AC_CONFIG_SUBDIRS([src test])```````
     ```````AC_CONFIG_FILES([Makefile])```````
     ```````AC_OUTPUT```````
