This page will take you through the basics of installing ROS as well as the python dependencies required for the rplidar_detection script.

# Installing ROS
**Prerequisite: Ubuntu 18.04 ("Bionic Beaver")**

This script is built with ROS Melodic in mind. [The official installation guide can be found here.](http://wiki.ros.org/melodic/Installation/Ubuntu) Here's the abridged version. Copy the following block and paste it into the terminal with CTRL-Shift-V


    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list' && \
    sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654 && \
    sudo apt update && \
    sudo apt install ros-melodic-desktop-full && \
    sudo rosdep init && \
    rosdep update && \
    echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc && \
    source ~/.bashrc && \
