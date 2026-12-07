# SO-101 ROS 2

![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-Jazzy-22314E?logo=ros&logoColor=white)
![Status](https://img.shields.io/badge/Status-Early_development-orange)

A ROS 2 implementation of the SO-101 robotic arm, focused on inverse kinematics and motion planning for the follower arm using MoveIt 2.

## Overview

The goal of this project is to integrate the SO-101 follower arm into the ROS 2 ecosystem and explore how it can be controlled through Cartesian end-effector targets rather than through a leader–follower teleoperation setup.

The initial focus is on creating an accurate robot description using URDF and Xacro, visualizing the robot in RViz2, and integrating the robot model with MoveIt 2 for kinematics and motion planning.

The project also aims to provide detailed, reproducible documentation explaining the implementation, configuration choices and development process.

> **Project status:** Early development. The roadmap below describes planned work, not currently available functionality.

## Objectives

- Create a modular URDF/Xacro description of the SO-101 follower arm.
- Define the robot geometry, joint axes, joint limits and coordinate frames.
- Visualize and validate the robot model in RViz2.
- Integrate the robot description with MoveIt 2.
- Explore forward and inverse kinematics and Cartesian target-based control.
- Document each development step, including configuration decisions and encountered issues.

Leader-arm integration and leader–follower teleoperation are not part of the current project scope.

## Development environment

| Component | Version / tool |
| --- | --- |
| Operating system | Ubuntu 24.04 LTS (Noble Numbat) |
| ROS distribution | ROS 2 Jazzy Jalisco |
| Robot | SO-101 follower arm |
| Robot description | URDF / Xacro |
| Visualization | RViz2 |
| Kinematics and motion planning | MoveIt 2 |
| Build system | colcon |

## Development roadmap

### Phase 1 — Robot description (URDF/Xacro)

The first milestone is to create and validate a kinematic model of the SO-101 follower arm independently of the physical hardware.

- [ ] Obtain and organize the robot meshes.
- [ ] Define links and joints using URDF/Xacro.
- [ ] Configure joint origins, axes and limits.
- [ ] Define visual and collision geometry.
- [ ] Define the base and end-effector coordinate frames.
- [ ] Configure `robot_state_publisher` and `joint_state_publisher_gui`.
- [ ] Visualize the robot and verify joint motion and TF frames in RViz2.
- [ ] Document the robot description and its design choices.

### Phase 2 — MoveIt 2 integration

The second milestone is to use the validated robot description for kinematics and motion planning.

- [ ] Generate a MoveIt 2 configuration using the MoveIt Setup Assistant.
- [ ] Define planning groups and end-effector configuration in the SRDF.
- [ ] Configure self-collision checking and joint limits.
- [ ] Select and configure an inverse kinematics solver.
- [ ] Test forward and inverse kinematics.
- [ ] Test reachable Cartesian position and orientation targets in RViz2.
- [ ] Test motion planning using the robot model without physical hardware.
- [ ] Document the MoveIt 2 configuration, kinematic limitations and test results.

### Future development

Further development will be decided after the robot description and MoveIt 2 integration are complete. Connecting planned motions to the physical follower arm is a longer-term objective; the hardware interface and control architecture have not yet been selected.

## Intended workflow

```mermaid
flowchart TD
    A[SO-101 geometry and joint parameters] --> B[URDF / Xacro]
    B --> C[RViz2 and TF validation]
    B --> D[MoveIt 2 configuration]
    E[Cartesian end-effector target] --> F[Inverse kinematics]
    D --> F
    F --> G[Joint-space goal]
    G --> H[Motion planning]
    H --> I[Visualize planned trajectory in RViz2]
```

Inverse kinematics determines joint configurations that achieve a desired end-effector target. Motion planning determines a feasible trajectory toward a goal while accounting for configured constraints and collisions.

The SO-101 arm has five arm joints plus a gripper actuator. Its arm therefore cannot generally achieve arbitrary six-dimensional Cartesian poses (three position and three orientation coordinates independently). Reachability and orientation constraints will be considered when configuring and testing inverse kinematics.