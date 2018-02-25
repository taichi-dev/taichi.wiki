# Installation

Make sure you have `python 3.5+` is required.

## One-Stroke Installation
```
wget https://raw.githubusercontent.com/yuanming-hu/taichi/master/install.py && python3 install.py
```
Suppoprted Platforms (open an issue if you find the script fails):
 - Ubuntu (gcc 5+)
 - Mac OS X (gcc 5+, clang 4.0+)
 - Windows (Microsoft Visual Studio 2017)

## Additional environment variable settings on Windows:
 (Suppose taichi is installed in `DIR/taichi`)
 * Add `DIR/taichi/python` to `PYTHONPATH`

# View results
```
python3 $TAICHI_ROOT_DIR/taichi/python/examples/server/main.py 
```
Then open page http://localhost:1111. Choose a simulation output, press `P` to play, `R` to change frame rate (faster/slower).

# Examples
Please see [examples](https://github.com/yuanming-hu/taichi/tree/master/projects/examples).
