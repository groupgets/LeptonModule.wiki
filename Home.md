Welcome to the LeptonModule wiki!


raspberrypi_capture

This is for the raspberry pi you have to enable the spi and i2c ports for this code to work.

1. sudo vi /etc/modules
1. add # in front of spi-bcm2708 and ic2-dev
1. to compile the code just run "gcc raspberry_pi_capture.c"
1. to capture an image run "sudo ./a.out"
1. an file called image.pgm will be created, you can use GIMP to view the image