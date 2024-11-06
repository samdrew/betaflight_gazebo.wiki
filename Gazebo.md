# Gazebo

Gazebo is a simulator that provides lots of useful off-the-shelf components and a flexible architecture for building and testing physical components in a virtual world. It is undergoing active development, provides good backwards compatibility, and is heavily used alongside [ROS2](https://www.ros.org) (although we will not be relying on ROS in this guide).

## Versions and Naming

The first thing to be aware about Gazebo is there are two simulators which use the same name and some of the same version numbers. The first is Gazebo, now known as Gazebo Classic, while the second is Ignition, now known as Gz Sim or just Gazebo. I mention this because when reading something about "Gazebo 8" online, it might be referring to either of Gazebo Classic from 2018 or Gazebo Ignition from 2023, and without being aware of this upfront many instructions found on the internet don't make sense.

![By Open Robotics - https://gazebosim.org/about, CC BY 3.0, https://commons.wikimedia.org/w/index.php?curid=143467601](https://upload.wikimedia.org/wikipedia/commons/thumb/3/31/Gazebo_Developement_Timeline.svg/2560px-Gazebo_Developement_Timeline.svg.png)

This is often countered by the naming, where Gazebo Ignition tries to use alphabetical naming scheme, rather than numerical. Throughout this guide we will only be working with the Gazebo Ignition stream, and perpetuating the ambiguity we will just be referring to it as Gazebo. 

## Installation

The documentation for installing Gazebo is available on their website [gazebosim.org](https://gazebosim.org/docs/all/getstarted/). 

We will be working primarily with Ubuntu, but also Mac.