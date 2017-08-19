# Adding Audio/Video and SOS input support to the MapMint4ME
## Google Summer of Code 2017
<Insert MapMint4ME logo here>
* Author   - Rajat Shinde
* Mentor 1 - [Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay)
* Mentor 2 - [Sittichai Choosumrong](https://wiki.osgeo.org/wiki/User:Sittichai_choosumrong)
* Mentor 3 - [Milan Antonovic](https://wiki.osgeo.org/wiki/Milan_Antonovic) 
* Organization - OSGeo, MapMint
* Developer Community - The Zoo Project

### Abstract

MapMint4ME is an Android application for [MapMint](http://mapmint.com/) web-service. MapMint is an internet-based **Geographic Information System** (GIS), which is designed to facilitate deployment of **Spatial Data Infrastructure** (SDI). An interactive relationship between geographic data, metadata, tools, and the users to use the spatial information in an efficient and flexible way defines a Spatial Data Infrastructure. MapMint4ME brings this capabilities to a mobile platform.
MapMint combines various different software in a complete and coherent web mapping platform. These web-services are built on top of the [ZOO-Project](http://zoo-project.org/). The ZOO-Project is an SDI manager which helps users in building their own maps and web-applications. The ZOO-Project at the heart is capable of deploying WPS data processing services, efficiently and easily. For this, it uses, [MapServer](http://mapserver.org/) as the [Open Geo-spatial Consortium](http://www.opengeospatial.org/ogc) (OGC) services engine. MapServer provides the following functionalities:
* [Web Map Service](http://www.opengeospatial.org/standards/wms) - Visualization and Analysis of geographical data
* [Web Coverage Service](http://www.opengeospatial.org/standards/wcs) - Accessing Image data
* [Web Feature Service](http://www.opengeospatial.org/standards/wfs) - Accessing geographic data in vector format

MapMint services provide a user-friendly interface to interact with these web services, ranging from simple map display to complex geographical operations.
The aim of this project was to include audio/video and SOS input capability to the MapMint4ME. The motivation behind the project was to provide users not only with a capability to store audio/video inputs but also to access Sensor Observation Services (SOS) data directly from the MapMint4ME. This will help a lot in monitoring remote locations by obtaining sensor readings from the sensors deployed at a remote location. Also, audio and video data are important features for creating an instance of the real world scenario. But, with pros comes cons too. The challenges for successful implementation can be of size. Even if the captured video files are stored in binary format as BLOBS in the embedded database, the application size increases as the video size increases. 

#### MapMint4ME before GSoC 2017:

MapMint4ME is an android application with the capability to record data on the field without internet connectivity. It gave users the facility to store any kind of alphanumeric data. Users were able to take photos, record their position, and view their current location on a map based on the configuration settings of their MapMint server. When the user returns back to a place with access to the internet, the recorded data can be uploaded back to the MapMint server.

#### My changes through this project:
In addition to the above mentioned capabilities, now users are able to store media files too. More importantly, sensor data can be obtained directly in the app. I used Temperature and Humidity sensor(DHT 11), Gas and Smoke sensor(MQ2), and the Bluetooth module(HC-05) along with Arduino UNO as the SOS module.

#### Future opportunities:
The range of Bluetooth module is limited. A future work involves accessing data from a remote SOS station. For this, the sensor readings will be required to upload on the internet, and then that data will be accessed and monitored through the Android app.
