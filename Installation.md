## Dependencies

**Install `Python 2.7 (64 bit)` and `pip` if you do not have these.** `Taichi` now supports only `Python 2.7`. We will add `Python 3` support but earlier versions like 2.6 will probably not be supported.)

And then install python dependencies via `pip`:
```
pip install numpy future futures watchdog Pillow scipy pybind11
```

Or **with MacPorts (OS X):**
```
port install python27 p27-numpy p27-future p27-futures p27-watchdog p27-Pillow p27-scipy p27-pybind11
```

============2017.05.05(Fri)============================

If there is no p27-pybind11 in MacPorts, please download the headers from [here](https://github.com/pybind/pybind11), and add this line in taichi/CMakeLists.txt:
```
...
execute_process(COMMAND ${PYTHON_EXECUTABLE} -c "import sys; import pybind11; sys.stdout.write(pybind11.get_include())"
        OUTPUT_VARIABLE PYBIND11_INCLUDE_DIR
        RESULT_VARIABLE PYBIND11_IMPORT_RET)

set(PYBIND11_INCLUDE_DIR "your_path/pybind11/include") #add this line

if (NOT PYBIND11_IMPORT_RET)
    message("    pybind11 include: " ${PYBIND11_INCLUDE_DIR})
...
```
=======================================================

Taichi depends on `Intel Embree`, and `Intel TBB`. `ffmpeg` is required
only if you would like to make videos.

If you have multiple versions of python, make sure the `python` command in your shell is the one you used, before executing `cmake`. If not, please specify the `python` executable as an option to cmake, like:

```
cmake .. -DPYTHON_EXECUTABLE:FILEPATH=/usr/bin/python2.7
``` 

## Mac OS X

### Prerequisites

Download and install [Intel Embree](https://embree.github.io/downloads.html) and [Intel TBB](https://www.threadingbuildingblocks.org/download#stable-releases).

Install [ffmpeg](https://ffmpeg.org/download.html) if you want to make videos with `Taichi`.


Append the following environment variables to ~/.bashrc: (replace the content of TAICHI_ROOT_DIR with your chosen folder)

``` shell
export TAICHI_ROOT_DIR='the root folder of taichi, like /Users/Iterator/repos/'
export TAICHI_NUM_THREADS=2 # or any other number
export PYTHONPATH=$TAICHI_ROOT_DIR/taichi/python/:$PYTHONPATH
```
[//]: # (**Maybe just on my MacOSX:** Every time you start a bash, please `source ~/.bashrc`, otherwise these environment variables won't be defined, and you will get `ImportError: No module named taichi` error when you run the **test** below.)

### Building
```shell

source ~/.bashrc

mkdir -p $TAICHI_ROOT_DIR
cd $TAICHI_ROOT_DIR
git clone https://github.com/yuanming-hu/taichi
git clone https://github.com/yuanming-hu/taichi_assets # Optional, only if you would like to run examples
cd taichi

# Build
mkdir build && cd build
cmake ..
make -j $TAICHI_NUM_THREADS
```
**CAUTION:** If you use MacPorts to install prerequisites, you may need to  
1. add `link_directories(/opt/local/lib)` to `CMakeLists.txt` to specify the library path of those prerequisites. Otherwise, you probably will get link error when `make -j 2`  
2. replace `set(PYTHON_LIBRARIES ${PYTHON_LIBRARY})` with `set(PYTHON_LIBRARIES "/opt/local/lib/libpython2.7.dylib")`. Otherwise, you probably will get `module not properly initialized` error when you run `Test your configurations`

## Linux (Ubuntu 16.04 for example)
Append the following environment variables to ~/.bashrc: (replace the content of TAICHI_ROOT_DIR with your chosen folder)

``` shell
export TAICHI_ROOT_DIR='the root folder of taichi, like /home/iterator/repos/'
export TAICHI_NUM_THREADS=2 # or any other number
export PYTHONPATH=$TAICHI_ROOT_DIR/taichi/python/:$PYTHONPATH
export LD_LIBRARY_PATH=/usr/lib64:$LD_LIBRARY_PATH
```

Install everything and build `taichi`:

```shell

# Reload environment varialbes

source ~/.bashrc

mkdir -p $TAICHI_ROOT_DIR

# Install prerequisites

sudo apt-get install git cmake build-essential g++ libtbb-dev alien dpkg-dev debhelper libpython2.7-dev  freeglut3-dev python-scipy python-tk python-imaging-tk python-pip ffmpeg
sudo pip install numpy future futures watchdog Pillow scipy pybind11

# Install g++-6 (if necessary)
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc-6 g++-6
export CXX=g++-6

# Clone the source
cd $TAICHI_ROOT_DIR
git clone https://github.com/yuanming-hu/taichi
git clone https://github.com/yuanming-hu/taichi_assets # Optional, only if you would like to run examples
cd taichi && mkdir build && cd build

# Install Embree

wget https://github.com/embree/embree/releases/download/v2.13.0/embree-2.13.0.x86_64.rpm.tar.gz
tar xzf embree-2.13.0.x86_64.rpm.tar.gz
sudo alien embree-lib-2.13.0-1.x86_64.rpm
sudo alien embree-devel-2.13.0-1.x86_64.rpm
sudo alien embree-examples-2.13.0-1.x86_64.rpm
sudo dpkg -i embree-lib_2.13.0-2_amd64.deb
sudo dpkg -i embree-devel_2.13.0-2_amd64.deb
sudo dpkg -i embree-examples_2.13.0-2_amd64.deb

# Build Taichi
cmake .. (or cmake .. -DPYTHON_EXECUTABLE:FILEPATH=/usr/bin/python2.7)
make -j 2
```

Done.

## Windows

Install [ffmpeg](https://ffmpeg.org/download.html) if you want to make videos with `Taichi`.

Setup:
 - Set two environment variables: `TAICHI_ROOT_DIR` to the root folder of taichi, like `D:\projects\`, and `PYTHONPATH` to `%TAICHI_ROOT_DIR%/taichi/python/`
 - Open a command line (cmd), do the following:

### Taichi builds on Windows with `Visual Studio 2015/2017`.

```cmd
cd %TAICHI_ROOT_DIR%
git clone https://github.com/yuanming-hu/taichi
git clone https://github.com/yuanming-hu/taichi_assets
cd %TAICHI_ROOT_DIR%\taichi
md build
cd build
cmake -G "Visual Studio 14 Win64" ..
msbuild /p:Configuration=Release /p:Platform=x64 /m taichi.sln
```

### Taichi builds on Windows with `MinGW`.

Install [MinGW-w64](https://sourceforge.net/projects/mingw-w64/) (only 64 bits supported and choose x86_64 not i686)

```cmd
cd %TAICHI_ROOT_DIR%
git clone https://github.com/yuanming-hu/taichi
git clone https://github.com/yuanming-hu/taichi_assets
cd %TAICHI_ROOT_DIR%\taichi
mkdir build
cd build
cmake .. -G "MinGW Makefiles"
make -j 2
```

`-j 2` specifies `TAICHI_NUM_THREADS` and you can change it into any other number


# Test Configurations

```shell
$ python -c 'import taichi as tc'
```
and there should be no errors.


# Hello World

Please see [examples](https://github.com/yuanming-hu/taichi/tree/master/python/examples).
