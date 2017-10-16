Welcome to the walkman_wiki wiki!

# OS
Linux Ubuntu 14.04 or 16.04.

# MATLAB VERSION
MATLAB R2014a is required. Other versions are not guaranteed to work.
You can download it from [Mathworks website](https://it.mathworks.com/downloads/) by clicking on the link _Click here to download any MathWorks release_ and using your UNIPI student credentials.

Open a terminal and run
```
cd ~/Downloads
unzip matlab_R2014a_glnxa64.zip
sudo sh ./install
```

During MATLAB installation, remember to create symbolic links for the executables as in [this figure](https://github.com/CentroEPiaggio/walkman_wiki/tree/master/img/matlab_symlink.png).

After the installation, open a terminal and run the command
```
matlab
```

# Needed packages
Install git. Open a terminal and run
```
sudo apt-get install git
```

# Step by step: Installation on a Ubuntu Machine

### Install CMake ###

* _sudo apt-get install cmake_
* _sudo apt-get install cmake-curses-gui_ (if you prefer the gui interface)

### Install a Compiler ###

* _sudo apt-get install g++_

### Install Libxml: read the xml files ###

* _sudo apt-get install libxml2-dev_

### Install GSL: numerical library ###

* _sudo apt-get install libgsl0ldbl_ (NOTE: if your OS is Ubuntu 16.04, this library may not be available. If so, you can write "_sudo apt-get install libgsl2 libgsl2:i386_")
* _sudo apt-get install libgsl0-dev_

### Install SDL 2.0: Graphs and interactions with the simulator (in real-time) ###

* _sudo apt-get install libsdl2-ttf-dev_

### Install Open JDK: Java for the real-time visualization ###

* _sudo apt-get install openjdk-7-jdk_ (NOTE: if your OS is Ubuntu 16.04, this Java version may not be available. If so, you can write "_sudo apt-get install openjdk-8-jdk_")

### Install Java 3d 

* _sudo apt-get install libjava3d-jni_

### Install IcedTea

* _sudo apt-get install icedtea-netx_

# Install Robotran
Go to http://www.robotran.be/download and download the latest version of the Robotran simulator. Quick link: http://www.robotran.be/downloads/Robotran.jnlp

Oper Robotran.jnlp [with IcedTea](https://github.com/CentroEPiaggio/walkman_wiki/tree/master/img/robotran_icedtea.png).

Set the MBProjects path, from here one named $MBPROJECTS_PATH. By default it should be
$MBPROJECTS_PATH=~/Documents/MBProjects

To make sure this directory is generated, on Robotran, click Tools->Install Examples.

# Get the walkman_robotran sources
Run the commands

    cd ~/Documents/MBProjects
    git clone https://github.com/CentroEPiaggio/walkman_robotran_edu_2017.git walkman_robotran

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
