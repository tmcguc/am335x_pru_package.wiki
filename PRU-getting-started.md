 * Welcome to the am335x_pru_package wiki!


following these instructions: http://blog.boxysean.com/2012/08/12/first-steps-with-the-beaglebone-pru/ 

I went ahead and installed: sudo apt-get build essential to install gcc etc.. followed instructions here:
>http://learn.adafruit.com/setting-up-io-python-library-on-beaglebone-black/installation-on-ubuntu

You will need to get dtc installed and running before pru works:
>http://rampic.com/beagleboneblack/
>I am sure there are better resources

Ladyada has some good infor about device trees and overlays:
>http://learn.adafruit.com/introduction-to-the-beaglebone-black-device-tree/overview

These are the guys who actually came up with the device tree:
>https://docs.google.com/document/d/17P54kZkZO_-JtTjrFuVz-Cp_RMMg7GB_8W9JK9sLKfA/edit?hl=en&forcehl=1#heading=h.pjzkl7cn920y


Hipster circuits has a nice page setting up the PRU device tree

> http://hipstercircuits.com/category/pru/


so we can compile code right on the beagle bone goes really fast.. so no need to muck about with cross compiling.
So far I was able to get both examples to work and modify them and re-compile.

PyPruss was a bit of a disappointment and didn't really make anything easier: but that is what i expect of hipsters: http://hipstercircuits.com/page/2/ git clone https://intelligentagent@bitbucket.org/intelligentagent/pypruss.git

References:
>http://www.element14.com/community/community/knode/single-board_computers/next-gen_beaglebone/blog/2013/05/22/bbb--working-with-the-pru-icssprussv2

>http://www.element14.com/community/message/75911/l/re-have-a-question-about-the-next-gen-beaglebone-ask-it-here#75911