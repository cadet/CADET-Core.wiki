### Requirements

* A C++11 capable compiler (e.g., GCC >= 4.7, Clang >= 3.3, MS Visual Studio >= 2010)
* [CMake](http://cmake.org/)
* IDAS of the [SUNDIALS](http://computation.llnl.gov/casc/sundials/main.html) package
* [HDF5](http://www.hdfgroup.org/HDF5/)
* [LAPACK](http://www.netlib.org/lapack/index.html)
* [MATLAB](http://www.mathworks.com) if you want to build the MATLAB interface

### Short and general instructions

1. Download and build the requirements. Note that CADET needs the HDF5-C++ library which is not built by default (use `--enable-cxx` when calling `./configure`).
2. Create a separate build directory for CADET since in-source builds are prohibited
3. Call `cmake` and use the environment variables `SUNDIALS_ROOT`, `HDF5_ROOT`, and `MATLAB_ROOT` to point CMake to the top level directories of the installed libs if it does not find them automatically. Use `-DCMAKE_INSTALL_PREFIX` to tell CMake the installation directory.
4. Start the build process and install
5. Copy the `CadetMex.mexa64`, `CadetMex.mexmaci64`, or `CadetMex.mexw64` from the `build-dir/src/cadet-mi` folder to the `src-dir/src/cadet-mi` folder containing the MATLAB files. Also copy the `libcadet-mex.so`, `libcadet-mex.dll`, or `libcadet-mex.dylib` from `build-dir/src/libcadet` to this directory. 

### Step by step guide

#### Windows

#### Linux

#### Mac OS X