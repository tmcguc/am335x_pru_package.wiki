`sudo dd if=/dev/sdc of=sdimage.img bs=4M`

`sudo dd if=./sdimage.img of=/dev/sdc bs=4M`



>[1476587.381430]  sdd: sdd1  
  
>[1476596.327716]  sdd: sdd1  
  
>[1476596.330495] sdd: detected capacity change from 3965190144 to 0
  
>mightydev2@mightydev2-desktop ~ $ ls
>am335x_edma         Documents     linux-dev               Mighty_EBIC_Python  qtcreator-4.2.0  Templates
>am335x_pru_package  Downloads     mayfly_logo_header.pdf  Music               rootfs           test.hdf5
>BBB                 Dropbox       MightLTS_3_19_15.img    Pictures            scikit-image     Untitled Folder
>BNLsdimage.img      figure_1.png  MightLTS_3_20_15.img    Public              SPIScan.c        untitled.ui
>cscope.out          gerbmerge     MightLTS_3_27_15.img    pycscope-master     SPIScan.p        Videos
>Desktop             Grs_.stl      MightLTS_4_20_16.img    qt5C                ssh-rsa
  
>mightydev2@mightydev2-desktop ~ $ sudo dd if=MightLTS_4_20_16.img.img of=/dev/sdd bs=4M'
