Welcome to the gsoc17-MapMint4ME wiki!

### Let's track-
**Week 1**: 31/05/2017 - 04/06/2017
* Studied about Table Module and Interoperability concepts.
* Worked upon and fixed the error I was getting in the Distiller mode. 
* Studied the user guide of MapMint for a complete understanding of the modules.
* Did some data mining and found workshops featuring MapMint, ZOO-project, and MapServer. Checked some of the workshops.
* Rectified the error with the Distiller module.
* Continued studying Android development and concepts of JAVA. 

* Task for upcoming days- 
  1. The primary task, for now, is to publish the local data of my region using MapMint.
  2. Modify the table module [mm_tables.ftypes](https://github.com/mapmint/mapmint/blob/master/template/sql/tables.sql#L28) so that it can work properly with MapMint4ME.

**Week 2**: 05/06/2017 - 11/06/2017
* Published local data of **Mumbai, India** and **IIT Bombay, India** using MapMint. More information can be obtained by referring to the following [link](https://github.com/mapmint/mapmint/issues/8).
* Setup the Tables and Importers module of MapMint.

* Task for upcoming days- 
  1. The primary task, for now, is to publish the tables using the Tables module using MapMint and access them from MapMint4ME.

**Week 3**: 12/06/2017 - 18/06/2017
* Published tables using Table Module of the MapMint successfully. 

* Task for upcoming days- 
  1. The published modules should be edited from the web interface (MapMint) as well as the Android application (MapMint4ME). So, I have to create **edition forms** using Tables module and access it from MapMint4ME. Also, some issues are needed to be resolved for the same. 

**Week 4**: 19/06/2017 - 25/06/2017
* Published tables using Tables Module of the MapMint successfully and rectified the issues.
* Edited the tables stored in the database from the Tables management module of the MapMint web instance. More information available at the [link](https://github.com/mapmint/mapmint/issues/9).
* Setup the MapMint4ME application in the Android Studio. Setup and connected with the local server for importing tables from the app, so that they can be edited from web instance as well as Android application.

* Task for upcoming days- 
  1. The primary task is to import the tables from the MapMint4ME application and then edit it. This will help in moving forward with the addition of audio/video capabilities in the app.

Please read my experience of GSoC Phase 1 in my recent blog post- [Mint your Map with MapMint: Google Summer of Code 2017](http://rajatshinde.blogspot.in/2017/07/mint-your-map-with-mapmint-google.html)

**Week 5**: 26/06/2017 - 02/07/2017
* Setup the [GetStatus](https://github.com/OSGeo/zoo-project/blob/master/zoo-project/zoo-services/utils/status/cgi-env/GetStatus.zcfg) service for my emulated Android device using the [ZOO-services](https://github.com/OSGeo/zoo-project/tree/master/zoo-project/zoo-services).

* Task for upcoming days-
  1. Now, the primary task is to connect the server of development machine to the MM4ME application in the emulated device.
  2. To setup the sensor module including Temperature sensor, Humidity sensor and Smoke sensor which will help in SOS input support in the MapMint4ME.

**Week 6**: 03/07/2017 - 09/07/2017
* Was able to connect the development server of my machine to the application from the emulated device.
* Studied about the sensors(temperature, humidity, and smoke) and microcontroller.

* Task for upcoming days-
  1. Currently, I am stuck in the [issue](https://pastebin.com/raw/NwKjJ3dn). If this is rectified, then I will be able to setup the database in the MM4ME application.

**Week 7**: 10/07/2017 - 16/07/2017
* Successfully imported tables from the MapMint4ME. Also, I was able to edit the tables from the application. more details are available at: [Link](https://github.com/mapmint/mapmint/issues/10). 
* Completed HTML file(camera.html) for video input. [Link to commit](https://github.com/omshinde/MapMint4ME/commit/c1d4f80ddc3f1d297cff174762f521e662dc6a46)
* Completed functions for audio and video input support in the MapMint4ME.java. [Link to commit](https://github.com/omshinde/MapMint4ME/commit/7bd0b2ae44d2415c600f5589a7d64aded445fce1)

* Task for upcoming days-
  1. Solve issues related to audio and video support java files.
  2. Store the captured media from the app to the database.
  3. Complete JavaScript files for audio and video support.

Issues: 1. The Camera in the emulator is creating permission error while performing the video recording. (Solved)

**Week 8**: 17/07/2017 - 23/07/2017
* Added HTML files for audio input support. The details can be obtained by following the [link](https://github.com/omshinde/MapMint4ME/commit/b97458fab44a2030c81c25107a1148c647359d46).
* Updated JS files for video recording. The details can be obtained by following the [link](https://github.com/omshinde/MapMint4ME/commit/7db691f57bb6cb04c2983011607cd56d0d97d4ce).
* Setup and calibrated sensors (DHT 11-Temperature and humidity, & MQ 2-Gas sensor) and Bluetooth module (HC- 05). The details can be obtained by following the [link](https://github.com/omshinde/MapMint4ME/tree/gsoc-2017-SOS/SOS).

* Task for upcoming days-
  1. Store the captured media from the app to the database and publish it from the MapMint4ME.
  2. Combine the sensors and the Bluetooth module as a single SOS unit. Transfer sensor data to the MapMint4ME application.

**Week 9**: 24/07/2017 - 30/07/2017
* Made changes to MapMint4ME.java for rectifying **NullPointerException** error in audio recording functions.
* Read about storing audio/ video files as BLOB (Binary format) in embedded database of Android application. Also, read about SQLite databases. (Some of the links have been added to the references below.)

* Task for upcoming days-
  1. Store the captured media from the app to the embedded database in BLOB format.
  2. Combine the sensors and the Bluetooth module as a single SOS unit. Transfer sensor data to the MapMint4ME application.

**Week 10**: 31/07/2017 - 06/08/2017
* Added video recording capability to the Edit tab of MapMint4ME.

* Task for upcoming days-
  1. Store the captured media from the app to the embedded database in BLOB format.
  2. Combine the sensors and the Bluetooth module as a single SOS unit. Transfer sensor data to the MapMint4ME application.

**Week 11**: 07/08/2017 - 13/08/2017
* Completed Video recording functionality for EDIT tab of MapMint4ME. The recorded video now gets stored in binary format in the embedded database of MapMint4ME. The details can be obtained by following the [link](https://github.com/omshinde/MapMint4ME/commit/cc451121f7a24539d09e9495c070547b5dc2274c).
* Setup the Bluetooth module (HC-05) successfully. 

* Task for upcoming days-
  1. Complete the SOS input capability. The data transferred from the Sensors should be accessed from the MapMint4ME. 
  2. Complete the documentation and prepare for the final project submission.

**Week 12**: 14/08/2017 - 20/08/2017
* Completed GetSos.java class for getting SOS readings from the SOS module. The details can be obtained by following the [link](https://github.com/omshinde/MapMint4ME/commit/5c8d2f65b0c2c1168fa176aba2e64bad0c93f906). 
* Completed and tested SOS input support in the real device- Xiaomi Redmi 3S prime 
* Started working on documentation

* Task for upcoming days-
  1. Complete the documentation and prepare for the final project submission.
  2. If time permits, work with the export functionality. 

### References
These are the links which I found useful.

* [Course on Android development for Beginners](https://classroom.udacity.com/courses/ud837)
* [Android references](https://developer.android.com/index.html)
* [Styling Android](https://blog.stylingandroid.com/)
* [Vocab glossary for Android](https://developers.google.com/android/for-all/vocab-words/?hl=en)
* [MapMint presentation 2012](https://pt.slideshare.net/djayzen/mapmint-foss4gcee-2012-presentation)
* [https://stackoverflow.com/questions/17529766/view-contents-of-database-file-in-android-studio](https://stackoverflow.com/questions/17529766/view-contents-of-database-file-in-android-studio)
* [Reference for networking and connecting localhost from emulator](https://stackoverflow.com/questions/1720346/how-to-get-the-android-emulators-ip-address)
* [SQLite online Manager](https://sqliteonline.com/)- It can be used to see the details of your SQLite database online.
* [Connecting Android emulated device to Localhost](http://www.bradcurtis.com/hosts-files-and-the-google-android-emulator/)
* [Checking service's status for CLI](http://droptips.com/quick-command-to-check-the-status-of-a-url-linux-bsd-os-x)
* [Android Webviews and GetUserMedia: Blog](http://www.flapjacksandcode.com/blog/2015/2/17/android-webviews-getusermedia-putting-it-all-together)
* [Android Web app using Android Webvie: A good tutorial](http://tutorials.jenkov.com/android/android-web-apps-using-android-webview.html#calling-from-javascript-to-the-android-web-app)
* [Storing Audio/Video/Text files in SQLitedatabase](http://easy-android.blogspot.in/2012/10/store-image-audio-video-in-database.html)
* [Lunar Monk's Blog to store image as BLOB](https://lunarmonk.wordpress.com/2011/06/13/android-sqlite-story-of-a-blob/)
* Some stack overflow answers: 
    1. [https://stackoverflow.com/questions/42594958/attempt-to-invoke-virtual-method-void-android-media-mediarecorder-prepare-on](https://stackoverflow.com/questions/42594958/attempt-to-invoke-virtual-method-void-android-media-mediarecorder-prepare-on) 
    2. [https://stackoverflow.com/questions/218384/what-is-a-nullpointerexception-and-how-do-i-fix-it](https://stackoverflow.com/questions/218384/what-is-a-nullpointerexception-and-how-do-i-fix-it)
    3. [https://stackoverflow.com/questions/27420945/java-lang-nullpointerexception-attempt-to-invoke-virtual-method-on-a-null-objec](https://stackoverflow.com/questions/27420945/java-lang-nullpointerexception-attempt-to-invoke-virtual-method-on-a-null-objec)
    4. [Solving the java-NullPointerException for invoking camera for video recording from the MapMint4ME 1](https://stackoverflow.com/questions/30896130/fileprovider-crash-npe-attempting-to-invoke-xmlresourceparser-on-a-null-string).
    5. [Solving the java-NullPointerException for invoking camera for video recording from the MapMint4ME 2](https://github.com/anjlab/android-inapp-billing-v3/issues/166)


The project wiki link is: [Wiki](https://wiki.osgeo.org/wiki/GSoC_17:_Add_Audio,_Video_and_SOS_input_support_in_MapMint4ME).

Note: The project is under development and the wiki will be updated regularly. So, keep visiting! :)
