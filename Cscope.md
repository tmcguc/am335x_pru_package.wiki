Install Cscope using :
sudo apt-get install cscope ctags vim


Once Cscope is installed run:

cscope -Rbkq in the Kernel directory

Useful file to map cscope functions to keys:  
http://cscope.sourceforge.net/cscope_maps.vim

http://pintosiiith.wordpress.com/2012/09/18/using-cscope-and-ctags-to-navigate-pintos-code/


Install vim plugin

http://www.thegeekstuff.com/2009/04/ctags-taglist-vi-vim-editor-as-sourece-code-browser/


start vim or gvim from same place as cscope.out file is located


To start using 
type  :cs add cscope.out 
:TlistToggle

go to function of interest and type "CTRL ]" to go to definition or "CRTL t" to go back