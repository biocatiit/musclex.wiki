![python logo](https://www.python.org/static/community_logos/python-logo-master-v3-TM.png)

In order to install the program, you need to install [python 2.7 or 3.6](https://www.python.org/) and some python modules which are not provided by PyPI or better to be installed through apt-get.

# Preparing #
There are some modules need to be installed before installing Muscle X. They are Pip, OpenCV, PyQT4 or PyQT5, gfortran, PyFAI and Cython. 

For Linux:
```
sudo apt-get update
sudo apt-get install python-pip libjpeg-dev libopencv-dev python-opencv python-qt4 cython pyfai gfortran
```

For Mac OS:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install opencv
brew install carts/qt4/pyqt
brew install gcc
sudo easy_install pip
sudo pip install pyfai
sudo pip install cython
```

For Windows:
```
pip install cython numpy pyqt5 opencv-python pyfai
```
Besides, [Microsoft Build Tools 2015 Update 3](https://www.visualstudio.com/vs/older-downloads/) is the minimal requirement
for building and running C extensions. (Basic functions from **Microsoft Build Tools 2015 Update 3** is enough for our
purpose. We do not need to install the whole Visual Studio.)  
Omit keyword *sudo* in the command of following parts when working on Windows.

# Installing
Run this command to install Muscle X programs
```
sudo pip install musclex
```
# Running a program
Simply run
```
musclex [program shortcut]
```
For example, run this command to run Bio-Muscle
```
musclex bm
```
If you get _ImportError: C extension: iNaT not built. If you want to import pandas from the source directory, you may need to run 'python setup.py build_ext --inplace --force' to build the C extensions first while you're running the program_, please re-install pandas by
```
pip install -U pandas
```

# Updating
```
sudo pip install -U musclex
```
if you do not need to update other dependencies, you can run
```
sudo pip install -U --no-deps musclex
```