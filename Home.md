## Welcome to the ESP32S3 DEXA-C097 HAT wiki!

This will be a placeholder page where we will document technical aspects of our SPI master board.


### A note about I2C

In order that I2C works and is pulled-up to 3.3V the 0Hm resistance or bridge needs to be soldered. It's the number 6 count starting above the I2C connector, just at the left of the SPI connector in the line where the SO pin is:

![Corrected labels](https://github.com/martinberlin/H-cinread-it8951/raw/main/components/assets/cinread-correct-IO.jpg)

If you compile the I2C scan example uncommenting it in CMakeLists:

`# 1st test I2C scan: Find your I2C addresses`
`set(app_sources "tests/it8951-i2c-scan.cpp")`


```
i2c scan:
Found device at: 0x49 -> IT8951 DEXA board
Found device at: 0x68 -> DS3231 RTC in this PCB
```

Now what still did not work is SPI together when I2C is also connected. Is like the DEXA board below expects either SPI or I2C connected but not both. Needs further research.