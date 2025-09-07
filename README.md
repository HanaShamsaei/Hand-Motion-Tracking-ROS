# Hand Motion Tracking with ROS and Turtlesim

This project implements a pipeline for capturing hand motion from video and replicating it in a robotic simulation. Hand landmarks are extracted using MediaPipe, the motion path is saved to a CSV file, and the trajectory is reproduced in ROS using Turtlesim.

## Project Overview
- A short video of hand motion is recorded and processed with MediaPipe and OpenCV.
- Selected hand landmarks are extracted frame by frame and stored as coordinates in a CSV file.
- A ROS package is developed to read the motion data and simulate the same path in Turtlesim.
- The turtle’s position and orientation are updated to follow the recorded hand trajectory.

## Implementation
1. **Motion Capture**: MediaPipe identifies key hand landmarks, and motion coordinates are exported.
2. **Data Processing**: Coordinates are saved in CSV format and scaled for the Turtlesim environment.
3. **ROS Simulation**: A Python node reads the CSV, computes positions and orientation, and controls the turtle via the `teleport_absolute` service.
4. **Launch File**: Automates initialization of Turtlesim and the custom simulation script.
