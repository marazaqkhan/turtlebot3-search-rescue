# TurtleBot3 Search and Rescue

I'm rebuilding my search and rescue course project in ROS2 (Humble) and Gazebo to understand every piece of it. The goal is a robot that maps an unknown indoor space, explores it on its own, and marks the position of victims.

**Status:** in progress. The robot plans its own path to a goal clicked in RViz and drives there in simulation.

## What works now

- **Mapping:** Cartographer builds the map, which is saved and loaded as a grid.
- **Localization:** AMCL gives the robot's position on the saved map.
- **Path planning, written from scratch:** breadth first search on the map grid. Walls are grown by the robot's radius so the path stays clear of them.
- **Driver node, written from scratch:** reads the robot's position, follows the path, and plans again each time a new goal is clicked.
- **Path display:** the planned path is published so RViz can draw it.

## What's next

- Dijkstra and A* to compare with breadth first search
- My own particle filter for localization
- AprilTag detection to mark victims
- Exploring the space without a person choosing goals

Daily notes are in [PROGRESS.md](PROGRESS.md).
