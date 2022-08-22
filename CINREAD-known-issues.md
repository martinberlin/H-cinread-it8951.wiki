Setting VCOM via SPI is keeping the HOST_HRDY (Busy pin) in busy state for 4.2 seconds.
After that an additional wait of 4 seconds needs to take place.
Only after that 8 seconds wait is possible to send the framebuffer or partial updates to the display.

We are in contact with them and trying to find a solution. 

For the best is to avoid setting VCOM per SPI but that inevitable leads to many epaper panels to have light gray backgrounds when you want to use plain white.

This is not an issue with our CINWRITE board since we are only the SPI Master and the provider of 5V to the Cinread board below.