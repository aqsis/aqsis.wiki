# Source Tree Layout

This page contains a developer's guide to the aqsis source tree layout in aqsis-1.5 and above, along with guidelines on how to extend it.

## Introduction

In aqsis-1.4 and below, the source tree organisation made it difficult to add new components, and difficult to `#include` the C++ parts of the aqsis libraries which were distributed to the end user. During the 1.5 development cycle, a new source tree structure was implemented with the following goals in mind:
* Have a consistent and well-defined manner with which end users can `#include` the aqsis libraries.
* Separate the public and private interface headers for the libraries to encourage modular design.
* Make the source tree and install trees as similar as possible.
* Make a distinction between the aqsis libraries and the executable tools which link to them.

Various libraries were surveyed before diving into the design (boost, llvm, openexr, fltk). It was generally agreed that separating the public headers into an include tree, and having a separate tree for the private headers and the source was the way to go.

## Source Tree

Here's the set of top-level directories as of the late stages of aqsis-1.5 (Jun 2009). These aren't expected to change dramatically, though some things may yet be moved around.

    aqsis/
    |-- cmake
    |-- distribution
    |-- doc
    |-- examples
    |-- include
    |-- libs
    |-- release-notes
    |-- shaders
    |-- thirdparty
    `-- tools

The top level directories can be separated into three main categories: main source, build/packaging and examples/documentation.

### Main Source Files

Here's the top-level directories which contain actual C++ source files:

    aqsis/
    |-- include
    |-- libs
    |-- thirdparty
    `-- tools

The **include** directory is the location for all public header files for the aqsis libraries. That is, headers defining library interfaces for other aqsis libraries and tools. Some but not all the files inside `include` are also distributed to the end users.

The `include` directory contains a single subdirectory `aqsis`. At compile time, the `include` directory is added to the compiler include path but none of the subdirectories are added. This means that include files should be included by relative path, for instance: 
``` c 
#include <aqsis/math/vector3d.h> 
``` 
All of the "traditional" C API headers like `ri.h` have been placed into `include/aqsis/ri/*` so that programs may add that directory to the compiler include path, and include the files without relative path: 

``` c 
#include "ri.h" 
```

The **libs** directory has a subdirectory for each aqsis library, each of which contains a collection of source files, private headers, and test sources. (By convention, tests are named with the `_test.cpp` suffix.) The structure of the `libs` and `include` directories are designed to match in most cases. However, libraries which are represented by a single header may have that header placed directly in `include/aqsis` directory for simplicity.

Small external libraries which have been imported into the aqsis source tree are contained in subdirectories of the **thirdparty** directory.

Finally, the **tools** directory contains all the tools which serve as end-user frontends and plugins to the core aqsis libraries. This includes command line executables like the renderer (aqsis) shader compiler (aqsl), etc. Plugins include the display drivers, plugin procedurals, DSO shadeops etc.

### Build and Packaging Files

The `cmake` and `distribution` directories contain build and packaging information:

    aqsis/
    |-- cmake
    \`-- distribution

Most parts of the build system are actually found in with the corresponding source files (a combination of `CMakeLists.txt` and `project.cmake` files). Extra helper files for the cmake-based build system live in the **cmake** directory.

The **distribution** directory contains the scripts and description files necessary for creating the distributable binary and source packages for linux, OS X and windows.

### Examples and Documentation

The final class of directories contain examples, documentation and auxilary files like the standard RenderMan shaders.

    aqsis/
    |-- doc
    |-- examples
    |-- shaders
    `-- release-notes

Documentation-related files go into **doc** - this includes files to build the developer documentation which is extracted from the source using [doxygen](http://www.doxygen.org), and any user documentation we may eventually decide to distribute. Example scenes are contained in the **examples** directory - these include files in RIB format demonstrating the various aqsis features, and any other examples (including source for example plugins). The **shaders** directory contains the standard renderman shaders, along with a small shader library which can be used in their own right, or as examples for users to follow. Finally, **release-notes** contains summary notes regarding past aqsis releases.

## Unresolved Issues

* Interface header naming convention potentially confusing?
* Core directory layout is possibly suboptimal - what dependency rules should we have between libs `#include` headers from the `libs/` dir?