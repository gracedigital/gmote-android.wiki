The the Gmote application directory and file structure is as follows:

* GraceRemote - contains the files for the user interface
 - assets
 - res - Android resource files folder
 - store - Contains the old application icon
 - src - the main source code folder
     * com
       * grace
         * remote
           * activities
            * upnp

* PlugPlayer - contains third party UPnP library files
 - TouchListView - the main source code folder
  * com
    * commonsware
      * cwac
        * tlv
 
* RecivaRemoteBase - contains the files to map requests and responses to activities
 - res - the main resource files folder
 - src - the main source code folder
  * com
    * plugplayer
      * recivaremote
        * activities
        * upnp

The first time you run a build, you'll also notice a build directory is created. This directory is not checked in and has the same structure as the release directory.