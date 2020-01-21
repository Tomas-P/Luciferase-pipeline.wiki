The pipeline runs and can be installed on Windows and Linux. This page provides installation instructions for both systems. 

## Windows Instructions

### steps
1. Download and install the latest JDK from [Oracle's website](https://www.oracle.com/technetwork/java/javase/downloads/index.html)
2. Download and install Python 3.7 from [python.org](https://www.python.org/), including pip
3. Download and install Fiji from [fiji.sc](http://fiji.sc/)
4. Use pip to install numpy, matplotlib, and Cython
5. Use pip to install PyJnius
6. Download and install the pipeline from this repository on GitHub
    * download it, unzip the folder, and move it to the desired location, rename if desired

## Linux instructions

### steps
1. Download and install Fiji from [fiji.sc](http://fiji.sc/)
2. Install python 3.7, tkinter, and pip, ideally from the systems package manager
    * example for debian (run in terminal): `apt-get install python3 python3-tk python3-pip`
3. Install a JDK for your system, ideally the default from the package manager
    * example for debian (run in terminal): `apt-get install default-jdk`
4. Use pip to install numpy, matplotlib, and Cython for python 3.7
5. Use pip to install PyJnius
6. Download and install the pipeline from this repository on GitHub

### script
If you do not want to do this manually, you could use [this script](https://github.com/Tomas-P/Luciferase-pipeline/blob/master/dependencies.sh), which should do the same things as the steps enumerated above.