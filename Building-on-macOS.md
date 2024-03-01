# Building on macOS

## Requirements and Dependencies

Aqsis requires the following tools and libraries to build on macOS...

* XCode - tested with version 15.0.1
* CMake
* zlib
* libtiff
* Boost - minimum 1.34.1, tested up to 1.83.0
* flex/bison

...and the following optional tools and libraries.

* Qt5
* OpenEXR
* libpng
* openMP
* Doxygen
* Sphinx

Most of the libraries are best installed using [Homebrew](https://brew.sh/) as this is the package manager used by the maintainers on macOS, however other installation options might also work and will need changes to the CMake options to find them if not supported.

## Getting the source

From git, get a copy of the current source, either as a clone or a zip.

`git clone https://github.com/aqsis/aqsis.git`

This will get the latest main branch in a folder called 'aqsis'.

## Building

Note: this is not meant to be a tutorial on the use of CMake or the macOS command line, it is assumed that the developer has rudimentary knowledge of these tools and is comfortable with the command line.

In the same directory as the 'aqsis' folder, create a new directory for the build.

`mkdir build && cd build`

Run CMake to configure the build.

`cmake ../aqsis`

If there are any missing dependencies identified by the CMake process, check the location of them on your machine. It may be necessary to run the CMake GUI to manually point the build at the libraries and tools.

`ccmake ../aqsis`

If you don't want to build all the things that require the optional dependencies, they can be switched off using the flags, either on the command line or in the CMake GUI using ccmake. This can allow you to streamline the build to only those elements you require and reduce the overhead of installing lots of dependencies.

### Common Issues

* Can't find Qt5.  
    The current reliance on Qt version 5, which Homebrew installs but doesn't link due to 6 being the default. To overcome this, run ccmake and set the 'Qt5_DIR' value manual, normally '/opt/homebrew/opt/qt@5/lib/cmake/Qt5'. If this doesn't work, run `brew info qt@5` to find where it's installed on your machine.
* TIFF library has a conflict with the type definition of uint64_t.  
    CMake may be finding the wrong TIFF library, make sure in ccmake that it's pointing to the Homebrew version.

The result once complete will be a Makefile in the build directory. If everything is ok, running make will now build the project.

`make`


Once built, the binaries will be built in the build hierarchy. It's possible to run from the build folder, but will require multiple environment variables to be define in order for aqsis to find the various components, such as display drivers, shaders etc. To install so that it is in the default configuration and easier to run, use make to install to the configured location, by default /usr/local/.

`make install`