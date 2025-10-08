**Project Overview

This project implements a Webots simulation of a RosBot navigating through multiple mazes using a frontier-based exploration strategy.
The goal of the robot is to autonomously explore the environment and sequentially reach two binary goals:

The yellow pillar

The blue pillar

The robot is tested across five different maze environments, each designed to evaluate its path planning, exploration efficiency, and obstacle avoidance capabilities.

**Features

Autonomous navigation in unknown environments.

Frontier-based exploration algorithm for efficient path planning.

Goal-directed navigation: first to the yellow pillar, then to the blue pillar.

Evaluation across 5 unique maze layouts in Webots.

Modular and extensible design for experimenting with other exploration strategies.

🛠️ Technologies Used

Webots (robot simulation environment)

Python (controller implementation)

Frontier-based exploration algorithm

ROS-like navigation concepts (occupancy grids, frontier detection, path planning)

📂 Project Structure
├── controllers/
│   └── rosbot_controller/   # Python code for robot navigation
├── worlds/
│   ├── maze1.wbt
│   ├── maze2.wbt
│   ├── maze3.wbt
│   ├── maze4.wbt
│   └── maze5.wbt
├── README.md
└── requirements.txt         # Dependencies 

**Installation & Usage

Install Webots
.

Clone this repository:

git clone https://github.com/Rkarande1/Autonomous-Robot-for-Maze-Exploration.git
cd rosbot-maze-exploration


Open one of the mazeX.wbt world files in Webots.

Assign the rosbot_controller to the RosBot in the simulation.

Run the simulation and observe the robot explore and reach the goals.


Reaches the yellow pillar first, then continues to the blue pillar.

Demonstrates robustness in handling different maze complexities.
