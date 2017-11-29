![python logo](https://www.python.org/static/community_logos/python-logo-master-v3-TM.png)

In order to install the program, you need to install [python 2.7](https://www.python.org/) and some python modules which are not provided by PyPI or better to be installed through apt-get.

# Preparing #
There are some modules need to be installed before installing Muscle X. They are Pip, OpenCV, PyQT4 or PyQT5, gfortran, PyFAI and Cython. For Ubuntu, you can simply run these commands
```
sudo apt-get update
sudo apt-get install python-pip libjpeg-dev libopencv-dev python-opencv python-qt4 cython pyfai gfortran
```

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

# Updating
```
sudo pip install -U musclex
```
if you do not need to update other dependencies, you can run
```
sudo pip install -U --no-deps musclex
```