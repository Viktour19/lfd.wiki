
* Install spacenavd using apt-get
    * `sudo apt-get install spacenavd`

* Install libspnav for spnav.h from this codebase - https://github.com/FreeSpacenav/libspnav

    * `git clone https://github.com/FreeSpacenav/libspnav`
    * `cd libspnav`
    * `sudo ./configure`
    * `sudo ./make`
    * `sudo ./make install`

* Append library location in /usr/local/lib/libspnav.so.0 to LD_LIBRARY_PATH
    * `LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/usr/local/lib/libspnav.so.0" `
* Export the variable
    * `export LD_LIBRARY_PATH`
* To test the setup, build and run the demo application located in https://github.com/Viktour19/lfd/tree/master/spacenavDemo

