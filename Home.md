Welcome to the diy-esp32-epub-reader wiki!

## Easy steps to build it

The only requirement is that you need to have VSCode with Platformio extension installed.
1. Pull the repository and library dependencies

```
    git clone --recursive git@github.com:atomic14/esp32-ereader.git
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
    