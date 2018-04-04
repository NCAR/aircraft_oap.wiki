Welcome to the aircraft_oap wiki!

### Documentation ###

Documentation is available on a per-program basis.

xpms2d - The users manual can be found online at 
http://www.eol.ucar.edu/raf/software/xpms2d.html

The OAP file format can be found at http://www.eol.ucar.edu/raf/software/OAPfiles.html

### Environment ###
The aircraft OAP utilities are written in C. They require netCDF library 3.0 or later.

The utilities build and run on any Unix/Linux operating system, including Mac OS X.

### Installation ###

To install these programs on your computer:

 * install netcdf-cxx-devel, if not already installed (will pull in netcdf-cxx, netcdf-devel, and netcdf)
 * install python-devel, if not already installed (needed by vardb)
 * git clone --recursive http://github.com/ncar/aircraft_oap
 * cd aircraft_oap
 * scons install

All programs will be installed in aircraft_oap/bin by default.