# Installation
Dependencies
Taichi depends on `Boost`, `Intel Embree`, and `Intel TBB`. `ffmpeg` is required
only if you would like to make videos.

## Mac OS X

### Prerequisites
With homebrew:
```shell
brew install boost --with-python
```
Download and install [Intel Embree](https://embree.github.io/downloads.html) and [Intel TBB](https://www.threadingbuildingblocks.org/download#stable-releases).

Install `ffmpeg` is you want to make videos.

### Building
```shell
mkdir output
cd output
mkdir tasks
cmake ..
make -j
```

### Environment variables
Add ~/python to `$PYTHON_PATH`
Add ~/output to `$TAICHI_BIN_DIR`
Add ~/tasks to `$TAICHI_OUTPUT_DIR`

### Test your configurations
```shell
$ python
```
```python
>>> import taichi as tc
```
There should be no errors.

## Linux (Ubuntu 16.04)
Add to ~/.bashrc:
``` shell
export TAICHI_ROOT='the root folder of taichi'
export TAICHI_BIN_DIR=${TAICHI_ROOT}/taichi/build
export TAICHI_OUTPUT_DIR=${TAICHI_ROOT}/taichi_outputs
export TAICHI_ASSET_DIR=${TAICHI_ROOT}/taichi_assets
export TAICHI_NUM_THREADS=2 # or any other number
export PYTHONPATH=${TAICHI_ROOT}/taichi/python/:${PYTHONPATH}
export LD_LIBRARY_PATH=/usr/lib64:${LD_LIBRARY_PATH}
```

Install everything and build `taichi`:

```shell
export TAICHI_ROOT='the root folder of taichi (usually contained taichi, taichi_assets, taichi_outputs)'
mkdir -p $TAICHI_ROOT
sudo apt-get install git cmake build-essential g++ libboost-python-dev libboost-system-dev libtbb-dev alien dpkg-dev debhelper libpython2.7-dev python-numpy freeglut3-dev python-opencv python-scipy
cd $TAICHI_ROOT
git clone https://github.com/IteratorAdvance/taichi
mkdir build
cd build

wget https://github.com/embree/embree/releases/download/v2.13.0/embree-2.13.0.x86_64.rpm.tar.gz
tar xzf embree-2.13.0.x86_64.rpm.tar.gz
sudo alien embree-lib-2.13.0-1.x86_64.rpm
sudo alien embree-devel-2.13.0-1.x86_64.rpm
sudo alien embree-examples-2.13.0-1.x86_64.rpm
sudo dpkg -i embree-lib_2.13.0-2_amd64.deb
sudo dpkg -i embree-devel_2.13.0-2_amd64.deb
sudo dpkg -i embree-examples_2.13.0-2_amd64.deb

cd taichi
mkdir build && cd build && cmake ..
make -j 2
```

TODO: remove opencv (just for displaying images) & scipy (gaussian filter in post processing)


## Windows

#Hello World
