# Installation
##Dependencies

Install `Python 2.7` if you do not have one.

```
pip install numpy future futures watchdog Pillow
```

Taichi depends on `Boost`, `Intel Embree`, and `Intel TBB`. `ffmpeg` is required
only if you would like to make videos.

If you have multiple versions of python, make sure the `python` command in `bash/zsh/fish` is the one you used when installing `boost::python`, before executing `cmake`. If not, please specify the `python` executable as an option to cmake, like:

```
cmake .. -DPYTHON_EXECUTABLE:FILEPATH=/usr/bin/python2.7
``` 

## Mac OS X

### Prerequisites
With homebrew:
Install boost (with boost::python)
```shell
brew install boost --with-python
brew install boost-python
```
Download and install [Intel Embree](https://embree.github.io/downloads.html) and [Intel TBB](https://www.threadingbuildingblocks.org/download#stable-releases).

Install `ffmpeg` if you want to make videos.

**With MacPorts** 
(if you use Python2.7)\s
port install python27 p27-numpy p27-future p27-futures p27-watchdog p27-Pillow (maybe also p27-scipy?)

Append the following environment variables to ~/.bashrc: (replace the content of TAICHI_ROOT_DIR with your chosen folder)

``` shell
export TAICHI_ROOT_DIR='the root folder of taichi, like /Users/Iterator/repos/'
export TAICHI_NUM_THREADS=2 # or any other number
export PYTHONPATH=$TAICHI_ROOT_DIR/taichi/python/:$PYTHONPATH
```
**Maybe only on my MacOSX: ** Every time you start a bash, please `source ~/.bashrc`, otherwise these environment variables won't be defined, and you will get `ImportError: No module named taichi` error when you run the **test** below.

You may have to change the 55th(**not necessarily at 55th**) line of CMakeLists.txt:
```
    set(PYTHON_LIBRARIES "/Users/Iterator/homebrew/Cellar/python/2.7.8_1/Frameworks/Python.framework/Versions/2.7/lib/libpython2.7.dylib")
```
to your libpython2.7.dylib. Usually OS X users have different versions of Python and CMake doesn't find the correct one and results in conflict with boost::python. I'll find a better solution soon.


### Building
```shell

source ~/.bashrc

mkdir -p $TAICHI_ROOT_DIR
cd $TAICHI_ROOT_DIR
mkdir taichi_outputs
git clone https://github.com/IteratorAdvance/taichi
git clone https://github.com/IteratorAdvance/taichi_assets # Optional, only if you would like to run examples
cd taichi

# Build
mkdir build && cd build
cmake ..
make -j 2
```

### Test your configurations
```shell
$ python
```
```python
>>> import taichi as tc
```
There should be no errors.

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

sudo apt-get install git cmake build-essential g++ libboost-python-dev libboost-system-dev libtbb-dev alien dpkg-dev debhelper libpython2.7-dev python-numpy freeglut3-dev python-scipy python-tk python-imaging-tk

cd $TAICHI_ROOT_DIR
mkdir taichi_outputs
git clone https://github.com/IteratorAdvance/taichi
git clone https://github.com/IteratorAdvance/taichi_assets # Optional, only if you would like to run examples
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

### Test your configurations
```shell
$ python
```
```python
>>> import taichi as tc
```
There should be no errors.

## Windows
Coming soon.

#Hello World

Please see [examples](https://github.com/IteratorAdvance/taichi/tree/master/python/examples).

#Common Questions

- When `import taichi as tc`, I get `TypeError: __init__() should return None, not 'NoneType'`

This is probably caused by differnt versions of python (like 2.7.10 v.s. 2.7.8) used in linking with boost::python and taichi, respectively. Make sure to use the same version.