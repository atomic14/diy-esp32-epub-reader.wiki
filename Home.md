## Hardware requirements

* [Lilygo EPD47 Epaper esp32-wrover](https://www.aliexpress.com/item/1005002006058892.html) this is the easiest way to try this out.
* [EPDiy PCB](https://github.com/vroland/epdiy/tree/master/hardware) and one of the supported parallel epapers. This option will be tested at the end of October 2021.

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

3. Hit the build icon

```
   pio run
```
Note that to use SPIFFs a preprocessor define needs to be added to plaformio.ini 

    -D USE_SPIFFS

This WiKi is a work in progress I just wanted to start it making a very short introduction on how to build it.

### Related research

[ED047TC2 epaper from Lilygo](https://github.com/martinberlin/cale-idf/wiki/Model-parallel-ED047TC1.h) A short analysis of this epaper and the initial research to make the touch component ([@martinberlin](https://github.com/martinberlin))

[TinyXML2](https://leethomason.github.io/tinyxml2) is the library we use to parse the ePub xhtml content.

[C++ unordered maps](https://en.cppreference.com/w/cpp/header/unordered_map) are used to parse the entities that are not replaced by TinyXML2. The list is editable and it's on the _lib/Epub/RubbishHtmlParser_ directory.