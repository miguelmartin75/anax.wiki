To compile, install, and use anax, the following libraries and C++ support is required:

- [`boost::dynamic_bitset`](http://www.boost.org/doc/libs/1_54_0/libs/dynamic_bitset/dynamic_bitset.html)
- [`boost::shared_ptr`](http://www.boost.org/doc/libs/1_54_0/libs/smart_ptr/shared_ptr.htm) or [`std::shared_ptr`](http://en.cppreference.com/w/cpp/memory/shared_ptr) support
- C++11 variadic templates (this is optional, but is reccomended)

# Building the Library

Unfortunately, at this time, this library does _not_ use [CMake](http://www.cmake.org/), since I currently do not know how to use it. Therefore you currently have these options:

1. Build the project with your own method (i.e. makefile, project files)
2. Include the source files (under the `include/` and `src/` directories) into your project

Either of these methods should work. Please note for the second method, you must have a search path to the `include/` directory.

### **NOTES**
> 
> 1. It is worth mentioning that I do have an Xcode project (since I develop with a Mac) within the repo at this current time of version 0.2, you could use that. However I must mention that build settings may not work. If it doesn't check the build settings and look at the include/library search file paths settings, and change them to the directory in which boost library is located on your machine.
> 2. I __will__ add support for CMake, or an alternative automatic building system for this library

# Including the library

To include the core of the library, please just use the following line:

```c++
#include <anax/anax.hpp>
```

All classes are located in the `anax` namespace. If you require a part of the library, but not all of it, you may do so. For example, when defining a component type in a seperate class:

```c++
#include <anax/Component.hpp>
```

Would be necessary.