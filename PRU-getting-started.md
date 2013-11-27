Welcome to the am335x_pru_package wiki!


following these instructions: http://blog.boxysean.com/2012/08/12/first-steps-with-the-beaglebone-pru/ I went ahead and installed: sudo apt-get build essential to install gcc etc.. follwed instructions here:
http://learn.adafruit.com/setting-up-io-python-library-on-beaglebone-black/installation-on-ubuntu

You will need to get dtc installed and running before pru works
    http://rampic.com/beagleboneblack/

Hipster circuits has a nice page setting up the PRU device tree

> http://hipstercircuits.com/category/pru/


so we can compile code right on the beagle bone goes really fast.. so no need to muck about with cross compiling.
So far I was able to get both examples to work and modify them and re-compile.

PyPruss was a bit of a disappointment and didn't really make anything easier: but that is what i expect of hipsters: http://hipstercircuits.com/page/2/ git clone https://intelligentagent@bitbucket.org/intelligentagent/pypruss.git