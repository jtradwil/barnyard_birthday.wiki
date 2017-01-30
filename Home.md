# EE5900 Introduction to Robotics Lab 3: Perception and Map Building

### Introduction and Description
This repository contains a ROS launch package that brings up a simulated Jackal robot in a provided world. The robot robot explores the world that it is in in order to map the environment. The project consists of three main parts, a script that implements the robots random exploration, the integration of the required nodes to capture the map of the environment, and a launch file to run all the required nodes. Each is described in further detail below.

##### Exploration Algorithm
To explore the environment the algorithm uses the laser sensor to avoid collision and to avoid flipping the robot. The algorithms works as follows. If there is a barrier too close to the left or the right of robot it will turn away from it. If the robot approaches a barrier head on, it will slowly backup and rotate until the forward path is clear. If the path is clear, the robot drives in a generally forward direction with random amounts of deflection. In testing, this algorithm has proved to provide great coverage of the navigable area, and should provide such satisfactory results in any world. As required by the assignment specifications, the script terminates after 10 minutes.

##### Mapping Integration
In order to generate a map of the environment as the robot is exploring it, the gmapping package is used. The slam_gmapping node which creates a 2-D map using laser scan data. This node is launched at the same time as the the simulation and the movement algorithm. In addition to gmapping, when the movement script terminates, a map_saver node is launched. The map_saver node saves the generated map to be saved to a file. 

##### Launch File
The launch file runs a gazebo simulation with a Jackal Robot in the provided world. In addition, it runs a slam_gmapping node, the exploration algorithm, and an instance of Rviz. 

### Installation and Usage


### Credits
The ROS package contained in this repository was developed for EE5900: Introduction to Robotics at the Michigan Technological University.

Assignment: Lab 3: Perception and Map Building

Team Members: Derek Chopp, Akhil Kurup, and James Radwill

Date: February 1, 2017
