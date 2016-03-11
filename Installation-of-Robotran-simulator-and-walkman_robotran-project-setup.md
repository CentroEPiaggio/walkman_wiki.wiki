Welcome to the walkman_wiki wiki!

# Needed packages
Follow the instructions in https://gitlab.robotran.be/walkman/coman_robotran/tree/master/StandaloneC to install all the required packages to compile on your machine.

# Install Robotran
Go to http://www.robotran.be/download and download the latest version of the Robotran simulator.

Set the MBProjects path, from here one named $MBPROJECTS_PATH. By default it should be
$MBPROJECTS_PATH=~/Documents/MBProjects

To make sure this directory is generated, on Robotran, click Tools->Install Examples.

# Get the walkman_robotran sources
Run the commands

    cd ~/Documents/MBProjects
    git clone git@gitlab.robotran.be:walkman/walkman_robotran.git

# Compile StandaloneC version
Run

    cd ~/Documents/MBProjects/walkman_robotran/StandaloneC/
    mkdir build
    cd build
    cmake ..
    

# Use in MATLAB/Simulink
After installing Robotran, a MATLAB restart is necessary.

    >> cd MBProjects/walkman_robotran/workR/Simulink
    >> compile_c_files



