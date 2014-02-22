# AutoTools

Random notes on the process of setting up and using AutoTools for the Mighty EBIC Codebase

_pkg-config_ should be installed (random error was occurring when it was not)

sudo apt-get install tree - very useful for recursively viewing directory trees

1. Setup your directory structure (using Tree to view)
2. Include a configure.ac in each DIR that can act independently (for us mighty_dma and mighty_pru)
3. run __autoscan__ in each DIR with a configure.ac file

**See AutoTools book FLAIM chapter for samples to configure.ac and Makefile.am files**