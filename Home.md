## Hardware requirements

* [Lilygo EPD47 Epaper esp32-wrover](https://www.aliexpress.com/item/1005002006058892.html) this is the easiest way to try this out.
* [EPDiy PCB](https://github.com/vroland/epdiy/tree/master/hardware) and one of the supported parallel epapers. This option is still not tested till end of October 2021.


## Easy steps to build it

The only requirement is that you need to have VSCode with Platformio extension installed.
1. Pull the repository and library dependencies

```
    git clone --recursive https://github.com/atomic14/diy-esp32-epub-reader.git
```

2. Upload some books in the file system (using platformio Terminal)

```
    pio run -t uploadfs
```

3. Hit build icon

```
   pio run
```
Note that to use SPIFFs a preprocessor define needs to be added to plaformio.ini 

    -D USE_SPIFFS

This WiKi is a work in progress I just wanted to start it making a very short introduction on how to build it.

### Related research

[ED047TC2 epaper from Lilygo](https://github.com/martinberlin/cale-idf/wiki/Model-parallel-ED047TC1.h) A short analysis of this epaper and the initial research to make the touch component ([@martinberlin](https://github.com/martinberlin))

[DIY-ePub reader repository](https://github.com/atomic14/diy-esp32-epub-reader)