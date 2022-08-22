Setting VCOM via SPI is keeping the HOST_HRDY (Busy pin) in busy state for 4.2 seconds.
After that an additional wait of 4 seconds needs to take place.
Only after that 8 seconds wait is possible to send the framebuffer or partial updates to the display.

We are in contact with them and trying to find a solution. 

[CODE EXAMPLE to reproduce this](https://github.com/martinberlin/epaper-weather-station/blob/main/main/it8951/weather-station.cpp#L460) In that CPP program a boot counter is being saved on NVS.
On pair number setVCOM is not called, in even numbers is set so you can see the difference we are speaking about here. 

For the best is to avoid setting VCOM per SPI but that inevitable leads to many epaper panels to have light gray backgrounds when you want to use plain white.

This is not an issue with our CINWRITE board since we are only the SPI Master and the provider of 5V to the Cinread board below.
Not setting VCOM means that you are not using the epaper with the VCOM voltage that comes mostly written in a label on the display. And also means you might have gray background since it's the reference voltage that should match the fabricant VCOM label. If it would be in the media that this 9.7" panels have, that ranges from -1.1 to -1.8 V it would be no problem. 

A default VCOM around **-1.5** Volt would be fine for most epapers. But being -2.6 is sadly too much having this unpleasant effect if you use white background.