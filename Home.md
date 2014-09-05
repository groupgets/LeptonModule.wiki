Welcome to the LeptonModule wiki!


raspberrypi_capture

This is for the raspberry pi you have to enable the spi and i2c ports for this code to work.

sudo vi /etc/modules
add # in front of spi-bcm2708 and ic2-dev
to compile the code just run "gcc raspberry_pi_capture.c"
to capture an image run "sudo ./a.out"
an file called image.pgm will be created, you can use GIMP to view the image