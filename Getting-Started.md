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

## Linux
## Windows

#Hello World
