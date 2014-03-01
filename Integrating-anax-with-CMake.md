Integrating anax with CMake is quite simple. You can either do it manually, or use the [`Findanax.cmake`][findanax] CMake module within the [`cmake/Modules`](../tree/master/cmake/Modules) directory.

To use the [`Findanax.cmake`][findanax] module, use the following code:

```cmake
# find anax
find_package(anax REQUIRED)

# if anax is found
if(ANAX_FOUND)
    # add the include directories
    include_directories(${ANAX_INCLUDE_DIR})
endif()

# ...

# create the executable that uses anax
add_executable(my_executable ${SOURCES})

# link it to anax
target_link_libraries(my_executable ${ANAX_LIBRARIES})
```

>**NOTE:**
>
> Your `CMAKE_MODULE_PATH` variable must be set to the correct directory, which [`Findanax.cmake`][findanax] is located within, in order for `find_package(anax)` to work (as `find_package(<X>)` looks for `Find<X>.cmake`).
> You can do so with the following code:
> ```cmake
> set(CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/cmake/Modules)
> ```

[findanax]: ../tree/master/cmake/Modules/Findanax.cmake
