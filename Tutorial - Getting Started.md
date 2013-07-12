# Dependencies

To compile, install, and use anax, the following libraries and C++11 support are required:

 - The following [boost](http://boost.org/) libraries:
	- [boost::dynamic_bitset](http://www.boost.org/doc/libs/1_52_0/libs/dynamic_bitset/dynamic_bitset.html)
- C++11 smart pointers (``std::shared_pointer``, ``std::unique_ptr``)

> ### **NOTES**
> 1. If you wish to not install the whole boost library on your machine, for whatever reason,  I have recently added all the boost headers required for the library, click [here](https://bitbucket.org/miguelishawt/anax-entity-system/downloads/boost_stripped_down.zip) if you wish to download it, if this link is broken you can download it in the [Downloads](https://bitbucket.org/miguelishawt/anax-entity-system/downloads) section. However, I recommend just installing boost, since it's such a handy library!

TODO: UPDATE LINKS/REQUIREMENTS FOR LIBRARY


# Building the Library

Unfortunately, at this time, this library does _not_ use [CMake](http://www.cmake.org/), since I currently do not know how to use it. Therefore you currently have these options:

1. Build the project with your own method (i.e. makefile, project files)
2. Include the source files (under the ``include/`` and ``src/`` directories) into your project

Either of these methods should work. Please note for the second method, you must have a search path to the ``include/`` directory.

### **NOTES**
> 
> 1. It is worth mentioning that I do have an Xcode project (since I develop with a Mac) within the repo at this current time of Version 0.2, you could use that. However I must mention that build settings may not work. If it doesn't check the build settings and look at the include/library search file paths settings, and change them to the directory in which boost library is located on your machine.
> 2. I __will__ add support for CMake, or an alternative automatic building system for this library

# Including the library

To include the core of the library, please just use the following line:

	#include <anax/anax.hpp>

All classes are located in the `anax` namespace.

# Moving On

Now that you have the library installed, you should checkout the [next](Tutorial - Using the Library.md) tutorial.