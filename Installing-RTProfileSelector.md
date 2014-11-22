* Go to the [releases page](https://github.com/marcapelini/RTProfileSelector/releases) and download the most recent release:
 * For Windows, you will need to download both "**Source code (zip)**" and "**RTProfileSelector.exe**"
 * For Linux you probably want to download the "**Source code**" (either zip or **tar.gz**) only and compile it into a binary (more on that later)
![](images/releases.png)

***

* Unpack the source to a folder on your computer:
 * On my Windows computer I have unzipped the "source" at "**C:\RTProfileSelector**"
 * On my Linux computer I have unzipped the "source" at "**/home/mc/Tools**" ("mc" is my username on the Ubuntu machine)

***

* Install **exiftools**

 "[Exiftools](http://www.aldeid.com/wiki/Exiftool) is a tool that manipulates meta information on pictures (reads, writes and edits meta information)".  I have used it to extract Exif fields from RAW files so that RTPS can have access to a variety of keys recorded by the camera. These keys and their values are what RTPS uses for its "rules".
 * For Windows you should download exiftool (zip file) from http://www.sno.phy.queensu.ca/~phil/exiftool/index.html. Then just unzip it and place "exiftool(-k).exe" in the same folder as you placed RTProfileSelector itself.  You then have to **manually rename** "exiftool(-k).exe" as "**exiftool.exe**" so that RTPS can correctly find and execute it:
![](images/rtps_folder.png)
 * For Ubuntu, the easiest way is to install from packages:

    $ sudo apt-get update  
    $ sudo apt-get install perl  
    $ sudo apt-get install libimage-exiftool-perl  

***
Next page: [[Integrating with RawTherapee|Integrating-with-RawTherapee]] 