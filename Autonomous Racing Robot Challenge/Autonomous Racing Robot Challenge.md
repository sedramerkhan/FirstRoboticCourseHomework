Autonomous Racing Robot Challenge
# Autonomous Racing Robot - Algorithm Overview & Research Answers

## Approach & Background
I built this idea starting from what I know about LEGO robotics and ultrasonic sensors, then adjusted it for a 2D LiDAR. Unlike a single ultrasonic sensor that gives one distance reading at a time, a LiDAR returns many distance values across many angles at once, so the robot can see different directions around it and pick where to go.

## Research Questions

1. **Free vs. occupied space:** Free space means the LiDAR returns a big distance value, so we can tell if there is an obstacle or not based on the reading.
2. **Safest direction:** The LiDAR returns the angle and distance in many directions, which helps decide which angle is the better one to take.
3. **Is the farthest point always safe?** It could not be safe if the path is narrow and does not fit the robot size.
4. **Considering robot width:** As mentioned in answer 3, the robot size is important in measurement to choose the right path that the robot can actually go through.
5. **Adjusting velocity before a sharp turn:** How far the robot is from an obstacle controls the velocity, a far obstacle means high velocity, and a near obstacle means low velocity, so LiDAR values control the velocity.
6. **Navigating without a map:** Taking real-time values from the sensor and controlling velocity and direction helps the robot navigate without a map.
7. **Continuously updating decisions:** It takes data in real time and updates decisions in real time as the robot moves.

## Reactive Navigation System Architecture (2D LiDAR-Only)
![System Architecture Diagram](SystemArchitecture.png)

### System Architecture Description

The system follows a real-time, closed-loop reactive pipeline (Perception → Planning → Control) that operates without a prior map, GPS, or SLAM.

**Perception (2D LiDAR Sensing)**
 
 The 2D LiDAR continuously scans the surrounding track and outputs real-time distance and angle measurements to the nearby walls.

**Planning (Distance/Robot Width Checker & Steering/Velocity Decision)**

 Using the incoming angles and distances, the planner checks clearances against the robot's physical width to filter out narrow spaces and find a safe, passable direction. Based on that path, it decides the target steering angle and target velocity.

**Control (Steering/Velocity Controller)**

 The controller receives the target angle and speed and sends the corresponding actuation commands to the robot's drive and steering system.

**Real-Time Feedback Loop**

 As the robot moves along the track, its position relative to the walls changes, immediately updating the wall distances captured in the next 2D LiDAR scan.