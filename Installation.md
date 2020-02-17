# Installation
This page will take you through the basics of installing ROS as well as the python dependencies required for the rplidar_detection script. 

## Installing ROS
**Prerequisite: Ubuntu 18.04 ("Bionic Beaver")**

Note: This should already be set up on the KSU Makerspace machine.

This script is built with ROS Melodic in mind. [The official installation guide can be found here.](http://wiki.ros.org/melodic/Installation/Ubuntu) Here's the abridged version:

Start with an apt-get update and upgrade.

Copy the following block and paste it into the terminal with CTRL-Shift-V. These are two individual commands, however the "&& \ " runs the next line upon the completion of each command.

    sudo apt-get update && \
    sudo apt-get upgrade

Next, install ROS. This block combines each step. 

Copy the following block and paste it into the terminal with CTRL-Shift-V

    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list' && \
    sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654 && \
    sudo apt update && \
    sudo apt install ros-melodic-desktop-full && \
    sudo rosdep init && \
    rosdep update && \
    echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc && \
    source ~/.bashrc

Done!

## Installing Python Dependencies
**Prerequisite: Python (installed by default in Ubuntu)**

Note: This should already be set up on the KSU Makerspace machine.


Python is installed by default in Ubuntu 18.04

Python packages are additional libraries and extensions that can be downloaded and implemented in your code. Rospy is installed when ROS is installed. Numpy and Matplotlib are included in the Sceintific Python Distribution. Others are standard and builtin.

Copy the following block and paste it into the terminal with CTRL-Shift-V

    sudo apt-get install python-numpy python-scipy python-matplotlib ipython ipython-notebook python-pandas python-sympy python-nose

Done!

## Installing RPLIDAR ROS Driver

**Prerequisites: ROS installed in Ubuntu**

Note: This should already be set up on the KSU Makerspace machine.



Open a terminal and use the following command to change the directory to /home/catkin_ws/src

Copy the following block and paste it into the terminal with CTRL-Shift-V

    cd ~/home/catkin_ws/src

Now that you're here, clone the RPLIDAR Github repository 

    git clone https://github.com/robopeak/rplidar_ros.git

Now catkin_make

Copy the following block and paste it into the terminal with CTRL-Shift-V

    catkin_make

Done!