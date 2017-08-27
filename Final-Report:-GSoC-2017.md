# Adding Audio, Video, and SOS input support to the MapMint4ME

<p align="left">
<img src="https://github.com/omshinde/MapMint4ME/blob/gsoc-2017-camera/examples/images/MapMInt4ME_logo.jpg" width="50" height="50">
</p>

## Google Summer of Code 2017

* Author   - Rajat Shinde
* Mentor 1 - [Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay)
* Mentor 2 - [Sittichai Choosumrong](https://wiki.osgeo.org/wiki/User:Sittichai_choosumrong)
* Mentor 3 - [Milan Antonovic](https://wiki.osgeo.org/wiki/Milan_Antonovic) 
* Organization - [OSGeo](http://www.osgeo.org/), [MapMint](http://mapmint.com/)
* Developer Community - [The ZOO Project](http://www.zoo-project.org/)

### Abstract

MapMint is an internet-based **Geographic Information System** (GIS), which is designed to facilitate deployment of **Spatial Data Infrastructure** (SDI). In an SDI, geographic data, metadata, tools, and the users are connected in an interactive manner in a framework so as to use the spatial information in an efficient and flexible way.
MapMint combines various different software in a complete and coherent web mapping platform, thus helping users in building their own maps and web-applications. These web-services are built on top of the [ZOO-Project](http://zoo-project.org/). The ZOO-Project, at the heart of MapMint, is capable of deploying WPS data processing services, efficiently and easily. For this, it uses [MapServer](http://mapserver.org/) as the [Open Geospatial Consortium](http://www.opengeospatial.org/ogc) (OGC) services engine. MapServer provides the following functionalities:
* [Web Map Service](http://www.opengeospatial.org/standards/wms) - Visualization and Analysis of geographical data
* [Web Coverage Service](http://www.opengeospatial.org/standards/wcs) - Accessing Image data
* [Web Feature Service](http://www.opengeospatial.org/standards/wfs) - Accessing geographic data in vector format

MapMint services provide a user-friendly interface to interact with these web services, ranging from a simple map display to complex geographical operations. MapMint4ME is an Android application for field data collection used for [MapMint](http://mapmint.com/) web-services.

The aim of this project was to include audio, video, and SOS input capability to the MapMint4ME. The motivation behind the project was to provide users not only with a capability to store audio/video inputs but also to access **Sensor Observation Services (SOS)** data directly from the MapMint4ME. This will help a lot in monitoring remote locations by obtaining sensor readings from the sensors deployed at a remote location. Also, audio and video data are important features for creating an instance of the real world scenario. But, with pros comes cons too. The challenges for successful implementation can be of size. Even if the captured video files are stored in the binary format as BLOBS in the embedded database, the application size increases as the video size increases. 

### MapMint4ME before GSoC 2017:

MapMint4ME is an android application with the capability to record data on the field without internet connectivity. It gives users the facility to store any kind of alphanumeric data. Users are able to take photos, record their position, and view their current location on a map based on the configuration settings of their MapMint server. When the user returns back to a place with access to the internet, the recorded data can be uploaded back to the MapMint server.

### Changes through this project:
In addition to the above-mentioned capabilities, now users are able to store media files too. More importantly, sensor data can be obtained directly in the app. I used **Temperature and Humidity sensor(DHT 11)**, **Gas and Smoke sensor(MQ2)**, and the **Bluetooth module(HC-05)** along with **Arduino UNO** as the SOS module.
After this project, the modified MapMint architecture can be thought of as shown in the following image:

<h5 align="center"> Modified architecture after including audio, video, and SOS input support in the MapMint4ME</h5><br>
<p align="center">
<img src="https://github.com/omshinde/MapMint4ME/blob/gsoc-2017-camera/examples/images/Modified_Arch_Mapmint.png" width="600" height="450">
</p>

### Future opportunities:
The range of Bluetooth module is limited. A future work involves accessing data from a remote SOS station. For this, the sensor readings will be required to upload on the internet, and then that data will be accessed and monitored through the Android app.

### Let's see some examples
The detailed explanation for storing audio/video data values and SOS data values can be obtained by following the link.
[Examples of Audio/Video and SOS input support](https://github.com/omshinde/MapMint4ME/tree/gsoc-2017-camera/examples#examples-of-audiovideo-and-sos-input-support)

### Link to project's OSGeo wiki: [Wiki](https://wiki.osgeo.org/wiki/GSoC_17:_Add_Audio,_Video_and_SOS_input_support_in_MapMint4ME)

### Link to commit history
All the changes made by me during GSoC 2017 can be followed through the below link, which directs to commit history.
[Commit history](https://github.com/omshinde/MapMint4ME/commits/gsoc-2017-camera)

### What's left?
* The audio/video data files and SOS data values, which are stored in tables, should be exported back to the MapMint. The exported values can be published on the map and analysed.
