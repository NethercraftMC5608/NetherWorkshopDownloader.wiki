# Please report any [issues](https://github.com/NethercraftMC5608/NetherWorkshopDownloader/issues)
this is a **pre pre pre alpha release** that interfaces with the brand new API, using Updis, but also includes new features such as a brand new download handler, which supports the updis part downloading, and has way more infomation such as ETA, download speed. And know you can know the API status of it processing or erroring out, having a better understanding than a regular Internal Server Error. The UI is based on chrome (For now), and uses the web driver, this is a temporary solution.

Please download one at a time, async is bugged.

## What is updis?

Updis is a old technology i made years ago which allows unlimited storage and archiving mods. Using discord API, it downloads in 25MB parts. Updis will automatically fetch the parts and download it using the handler. And extract using 7z and lz4.

## Prerequisites

The GUI needs chrome, or edge, any chromium browser (not tested, and chrome is recommended), It needs the Chrome Driver/Web driver

## Use in browser / without GUI.

Install the extension file `nether_workshop_downloader-0.1.9' to add the download button found on API, it can be used on any browser like firefox.

## Why is there always a "DLSAP" file in directory?
It is just a 1 byte indicator for tkinter. You can delete it. It will be fixed.

## Experimental Features.

### Collections are very very very experimental, they don't work correctly, please use with caution.

## Endpoints

`http://127.0.0.1/fetch?id=`

`http://127.0.0.1/fetchcollection?id=`

## Video:
https://www.youtube.com/watch?v=3a0Z16iRJQk

# Known Issues PLEASE READ:

**The downloader directory path must not include spaces. For example D:\new downloader\nwddv0.01 will not work, however if you rename the folder D:\newdownloader\nwddv0.01 It will work. This is a major issue.**




This is compiled in Nuitka, expect false positves on antivirus software as many flag obfuscated code.

Download: https://github.com/NethercraftMC5608/NetherWorkshopDownloader/releases/download/nwddv0.01/nwddv0.01.zip