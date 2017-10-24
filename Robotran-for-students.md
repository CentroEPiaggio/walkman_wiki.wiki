Welcome to the walkman_wiki wiki!

# Prerequisites

## OS
Linux Ubuntu 14.04 or 16.04. NOT supported 17.04 and 17.10 (something in that kernel makes Simulink crash).

## MATLAB VERSION
MATLAB R2014a is required (MATLAB R2017b has been broadly tested and seems to work too). Other versions are not guaranteed to work.
You can download it from [Mathworks website](https://it.mathworks.com/downloads/) by clicking on the link _Click here to download any MathWorks release_ and using your UNIPI student credentials.

Open a terminal and run
```sh
cd ~/Downloads
unzip matlab_R2014a_glnxa64.zip
sudo sh ./install
```

During MATLAB installation, remember to create symbolic links for the executables as in this figure:

![enable_matlab_symbolic_links](https://raw.githubusercontent.com/CentroEPiaggio/walkman_wiki/master/img/matlab_symlink.png)


After the installation, open a terminal and run the command
```sh
matlab
```
to check that everything went well.

## Git
You need git to pull walkman source. If you don't have it, opena a terminal and run:
```sh
sudo apt-get install git
```

# Installation on a Ubuntu Machine

Quick tip: if you want to try to install all required packages at once, try to run:
```sh
sudo apt-get install cmake g++ libxml2-dev libgsl0ldbl libgsl0-dev libsdl2-ttf-dev openjdk-7-jdk libjava3d-jni icedtea-netx
```
If everything runs without errors, you can jump directly to [_Install Robotran_ section](#install-robotran), otherwise run through the step-by-step guide.

## Step-by-step

### Install CMake ###

```sh
sudo apt-get install cmake
```

or, if you prefer the gui interface:

```sh
sudo apt-get install cmake-curses-gui
```

### Install a Compiler ###

```sh
sudo apt-get install g++
```

### Install Libxml: read the xml files ###

```sh
sudo apt-get install libxml2-dev
```

### Install GSL: numerical library ###

```sh
sudo apt-get install libgsl0ldbl libgsl0-dev
```

NOTE: if your OS is Ubuntu 16.04, `libgsl0ldbl` may not be available. If so, you can write:

```sh
sudo apt-get install libgsl2 libgsl2:i386
```

### Install SDL 2.0: Graphs and interactions with the simulator (in real-time) ###

```sh
sudo apt-get install libsdl2-ttf-dev
```

### Install Open JDK: Java for the real-time visualization ###

```sh
sudo apt-get install openjdk-7-jdk
```

NOTE: if your OS is Ubuntu 16.04, `openjdk-7-jdk` may not be available. If so, you can write:

```sh
sudo apt-get install openjdk-8-jdk
```

### Install Java 3d

```sh
sudo apt-get install libjava3d-jni
```

### Install IcedTea

```sh
sudo apt-get install icedtea-netx
```

# Install Robotran
Go to http://www.robotran.be/download and download the latest version of the Robotran simulator. Quick link: http://www.robotran.be/downloads/Robotran.jnlp

Oper Robotran.jnlp with IcedTea:

![open_with_icedtea](https://raw.githubusercontent.com/CentroEPiaggio/walkman_wiki/master/img/robotran_icedtea.png)

Set the MBProjects path, from here one named $MBPROJECTS_PATH. By default it should be $MBPROJECTS_PATH=~/Documents/MBProjects

To make sure this directory is generated, on Robotran, click Tools->Install Examples.

# Get the walkman_robotran sources
Run the commands

```sh
cd ~/Documents/MBProjects
git clone https://github.com/CentroEPiaggio/walkman_robotran_edu_2017.git walkman_robotran
```

# Use in MATLAB/Simulink
After installing Robotran, a MATLAB restart is necessary.
When MATLAB starts, you should see the following lines at the MATLAB command prompt

```
MBSpath added to Matlab path
>>
```

if the installation was ok.

Then, to compile the files needed to simulate the humanoid robot, run the following commands from the MATLAB command prompt

```
>> cd ~/Documents/MBProjects/walkman_robotran/workR/Simulink
>> compile_c_files
```

# Troubleshooting
## JNI and CMake (Ubuntu 16 Xenial)
If running `cmake ..` gives problems in finding the JNI_LIBRARIES follow the guide at [this link](https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-get-on-ubuntu-16-04) to install Java 8 (`sudo apt-get install oracle-java8-installer`) and configure it (set the `JAVA_HOME` environment variable as suggested). This should fix the issue.
