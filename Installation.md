There are multiple ways to install.
Here is one that works for 64 bit Debian based systems.
Steps:
1. Open terminal
2. type `mkdir Luciferase && cd Luciferase && wget https://raw.githubusercontent.com/Tomas-P/Luciferase-pipeline/master/install.sh && bash install.sh`
3. Press Enter

If you need to install on a 32 bit Linux system, replace the 64 in the Fiji name in constants.py with a 32 and replace the 64s in dependencies.sh with 32s.
```
If you need to install on a system like Windows or Mac
1. download all files from this repository
2. install the appropriate ImageJ                               |
3. install Python >= 3.5.3                                      |  If you have not done so already
4. install the python libraries pandas, numpy, and matplotlib   |
5. edit the constants.py file so that IMAGEJ refers to the correct location
```