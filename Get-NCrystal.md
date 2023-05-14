
There are various manners in which one might acquire NCrystal. We mention a few on this page. No matter how you get it, proceed to the After installation, you are ready to [[Using-NCrystal]] page afterwards.

# 1. Install via conda

NCrystal is available in the conda-forge channel, for instance via the command:

```
conda -c conda-forge ncrystal
```

This should give you a fully-functional NCrystal release.

# 2. Install from source

## 2.1 Getting the source

First step in installing NCrystal is to download the source distribution. Most users should simply download the latest [release from this page](https://github.com/mctools/ncrystal/releases) as a tar-ball or zip-file which must then be unpacked. It is of course also possible to simply clone the github repository. We are always very careful to ensure that the HEAD of the master branch is always containing the lastest recommended release.

## 2.2 Building the source and installing

Please refer to the instructions in the [INSTALL](../blob/master/INSTALL) file which comes with the source distribution. Note that most users will need [CMake](https://cmake.org/) installed (v3.10 or later), a C/C++ compiler with C++11 support, and Python (v3.6+ or later) in order to proceed.

# 3. Get it along with some other software.

Some users will get NCrystal available along with their other software. Most notably, the McStas releases on non-Windows platform often include an NCrystal installation in the `$MCSTAS` directory. To enable it, source the `setup.sh` script found therein (note: it might be eventually by moved to a different folder or renamed to ncrystal-setup.sh or something similar). Once you have found it, sourced it by typing e.g. `. $MCSTAS/share/NCrystal/setup.sh` in a terminal.
