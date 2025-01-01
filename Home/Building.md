## Introduction

[CMake](https://cmake.org/) does not build the project. It is used to generate the files used by
your desired build tool (Ninja, Unix Makefiles, Xcode, etc.).

## TL;DR (For the Impatient)

1. Get the source:
   ```
   $ git clone https://github.com/nouveaus/kaolin
   ```

2. Run CMake:
   ```
   $ cmake -S kaolin -B build -G Ninja -DCMAKE_TOOLCHAIN_FILE=TOOLCHAIN_PATH
   ```

3. Build the project:
   ```
   $ cmake --build build
   ```

## Build system requirements

The host system must have the following dependencies:

- CMake, at least version 3.28
  - A CMake generator, for example Ninja. To see a list of the available generators on your system, execute
- An x86 cross compiler
  - Instructions for building a cross compiler can be found [here](https://wiki.osdev.org/GCC_Cross-Compiler)
  ```
  $ cmake --help
  ```

## Toolchain requirements

A toolchain file must be created to ensure the cross compiler is used in the build process.

An example toolchain file can be found [here](https://github.com/nouveaus/kaolin/blob/main/docs/kaolin_toolchain.cmake).

CMake should then be configured to use the toolchain for the build process:
    ```
    $ cmake -S kaolin -B build -G Ninja -DCMAKE_TOOLCHAIN_FILE=PATH_TO_TOOLCHAIN
    ``` 
flag so that the project builds correctly.


## Configuring

Run CMake to configure your build, e.g. `cmake -B build -G Ninja`.

Extra configuration options may be passed here with `-DVARIABLE=value`.

## Building

```
$ cmake --build build
```

## Testing

The OS image will be produced in `build/os.img`.

There is a task to automatically launch this with QEMU, if available:

```
$ cmake --build build -t run
```
