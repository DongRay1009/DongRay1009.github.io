---
permalink: /
title: ""
excerpt: "Robotics and autonomous systems engineer working across ROS 2, SLAM, navigation, perception, and robot learning."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

# Robotics & Autonomous Systems Engineer

I build reliable robot software from sensing to motion. My work spans **ROS 2**, **SLAM**, **Nav2**, embedded systems, visual perception, manipulation, and reinforcement learning for humanoid control.

I earned a B.Eng. in Robotics and Mechatronic Systems Engineering from the University of Detroit Mercy with a **3.70/4.00 GPA** and am continuing there in the M.Eng. program. Before UDM, I studied Mechanical Design, Manufacturing, and Automation at Beijing University of Chemical Technology.

<span style="color: #d33;"><strong>I am actively seeking full-time roles in robotics, autonomous systems, embedded robotics, and robot learning.</strong></span>

[GitHub](https://github.com/DongRay1009) · [LinkedIn](https://www.linkedin.com/in/dong-xianglei-5256ba398/) · [Download CV](/Dong_CV.pdf)

# 🔥 News

- *2026.05*: Graduated from the University of Detroit Mercy with a B.Eng. in Robotics and Mechatronic Systems Engineering.
- *2026.05*: Completed the Milk Dragon ROS 2 autonomous ground vehicle and validated its mapping and navigation stack.
- *2025.05*: Won First Prize at RoboCup@Home China Open.
- *2024.07*: Joined State Grid Intelligence Technology Co., Ltd. as a hardware and software engineering intern.

# 📝 Selected Projects

<div class='paper-box' id='drone-vla'><div class='paper-box-image'><div><div class="badge">Drone VLA</div><img src="/images/drone-vla.svg" alt="Illustration of a drone passing to the right of a pillar and returning to its original path" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Vision-Language-Action Navigation for Search and Rescue UAVs** · *Jun. 2026 – Present*

**Xianglei Dong** · Advised by Dr. Mariam Faied, University of Detroit Mercy

How can a drone follow “pass the pillar on the right” when it has to turn left to rejoin its path? I built a ROS 2 system that remembers the requested side throughout the maneuver and checks each velocity command against the latest depth image.

- I fine-tuned the policy offline using **196 RGB-D pairs** from manually piloted DEXI flights.
- In Isaac Sim, the original policy completed **7 of 8 held-out trials** with no collisions, two near misses and one timeout. Both the original and adapted policies completed all 12 paired development scenarios.

*Manuscript completed* · Safety-Grounded Vision-Language and LLM Framework for Rescue-Oriented UAV Navigation in Disaster Environments

</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Humanoid RL</div><video autoplay loop muted playsinline preload="metadata" poster="images/humanoid-isaac-gym-poster.jpg" aria-label="Cropped Isaac Gym recording of humanoid motion-tracking evaluation"><source src="images/humanoid-isaac-gym-evaluation.mp4" type="video/mp4"></video></div></div>
<div class='paper-box-text' markdown="1">

**PPO Variants for Humanoid Motion Tracking** · *Sep. 2025 - Nov. 2025*

**Xianglei Dong**

- Trained and evaluated five PPO variants for motion tracking on a 23-joint Unitree G1 humanoid using NVIDIA Isaac Lab and Isaac Sim.
- Reproduced PPO and Delta Action PPO baselines, then developed an optimized residual-policy variant that decoupled baseline and residual networks to reduce gradient conflicts.
- Achieved a mean reward of **5.03** with a coefficient of variation of **0.068**; completed 6,000 iterations in about 2.5 hours on an RTX 4090.

*Footage: cropped and enlarged recording of an early Isaac Gym evaluation run. The later experiments described here were conducted in Isaac Lab.*

</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ROS 2 / IGVC</div><img src='images/igvc-autonomy-concept.png' alt="Concept visualization of a Pioneer research robot using SLAM and Nav2" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**ROS 2 Autonomous Ground Vehicle for IGVC** · *Team Lead and Core Autonomy Developer, Aug. 2025 - May 2026*

**Xianglei Dong**, *Kaisheng Zhang, Boyi Zhang, Boni Zhang*

- Led development of the Pioneer 3DX autonomy stack in ROS 2 Humble. I owned mapping and localization with SLAM Toolbox, Nav2 integration and DWB tuning, frontier exploration, TF and motion-control integration, and maintenance of the ROS 2 Pioneer driver.
- Teammates separately owned the E-stop, camera-perception, and LiDAR modules, then integrated the modules and tuned the final task-execution workflow.
- Resolved TF latency, SLAM queue saturation, and lifecycle startup issues. Validation reached **-0.077 s TF delay**, **zero SLAM frame drops**, **12.4 cm mean point-navigation error**, and a stable **10.5 Hz command loop**.

*Image: project concept visualization.*

</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">RoboCup</div><img src='images/RoboCup.gif' alt="RoboCup home-service robot demonstration" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Intelligent Home Service Robot Based on ROS**](https://www.bilibili.com/video/BV1Yw4m1S7pn/?share_source=copy_web&vd_source=1d11b082e214e205bf1127f07df592b2) · *Feb. 2024 - May 2025*

*Jiawei Xia*, **Xianglei Dong**, *Wengcong Zhang, Boyi Zhang, Yutong Sun*

- Developed a Kinova Gen2 and Azure Kinect service robot for guest reception, voice interaction, recognition, navigation, cleaning, and manipulation.
- Integrated Azure AI Speech with a finite-state machine; used Cartographer, IRIS LaMa, DWA, and A* for mapping, localization, and planning.
- Connected YOLOv8 3D perception and GraspNet 6D grasp generation to the ROS manipulation stack.

</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">LeRobot</div><img src='images/Lerobot.gif' alt="Leader-follower robotic arm trained with ACT" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Reproducing and Training ACT from the LeRobot Project**](https://www.bilibili.com/video/BV1u3kmYFEzM/?share_source=copy_web&vd_source=1d11b082e214e205bf1127f07df592b2) · *Nov. - Dec. 2024*

*Jiawei Xia* (equal contribution), **Xianglei Dong** (equal contribution)

- 3D printed, assembled, and brought up a leader-follower robotic arm platform for imitation-learning experiments.
- Reproduced the ACT training pipeline, collected a custom dataset, and trained the arm to organize objects on a desktop.

</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">RoboMaster</div><img src='images/RM_sim2real.gif' alt="RoboMaster Sim2Real robot localization demonstration" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**ICRA RoboMaster University Sim2Real Challenge 2024**](https://www.bilibili.com/video/BV1ugbKeaEhx/?share_source=copy_web&vd_source=1d11b082e214e205bf1127f07df592b2)

*Jiawei Xia*, **Xianglei Dong**, *Wengcong Zhang, Boyi Zhang*

- Estimated box poses from ArUco detections and extracted transformation and rotation matrices.
- Combined an Extended Kalman Filter with an omnidirectional robot to improve localization and pose estimation.

</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">RViz Plugin</div><img src='images/waypoint_nav_plugin.gif' alt="RViz multi-waypoint navigation plugin" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**RViz Plugin for Multi-Point Navigation**](https://github.com/DongRay1009/waypoint_nav_plugin)

**Xianglei Dong**

- Developed a custom RViz tool that records selected goal poses and visualizes them in the navigation interface.
- Implemented automatic multi-point traversal to remove repetitive manual coordinate entry during robot tests.

</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Robot Perception</div><img src='images/graspnet.jpg' alt="YOLOv8 and GraspNet robotic grasp perception result" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**YOLOv8 GraspNet ROS**](https://github.com/DongRay1009/yolov8_graspnet_ros)

**Xianglei Dong**

- Built a ROS perception pipeline that combines YOLOv8 object detection with GraspNet 6D grasp-pose generation for robotic manipulation.

</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">3D Vision</div><img src='images/yolo_3d_detection.gif' alt="ROS-based YOLOv8 3D object detection visualization" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**YOLOv8 3D Detection for ROS**](https://github.com/DongRay1009/yolov8_3d_ros)

**Xianglei Dong**

- Developed a ROS Noetic pipeline that combines YOLO detections with depth data to estimate 3D bounding boxes and object poses for navigation and manipulation.

</div></div>

# 🏅 Honors and Awards

- *2025.05*: First Prize, RoboCup@Home China Open.
- *2024.11*: Second Prize, ICAN International Contest of Innovation.
- *2024.05*: Second Prize, RoboCup@Home China Open.

# 📖 Education

- *Aug. 2026 - Present*: M.Eng. in Electrical and Computer Engineering (ECE), University of Detroit Mercy, Detroit, MI. **Robotics and autonomous systems focus.**
- *Aug. 2025 - May 2026*: B.Eng., Robotics and Mechatronic Systems Engineering, University of Detroit Mercy, Detroit, MI. **GPA: 3.70/4.00, Dean's List.**
- *Sep. 2022 - Jul. 2025*: B.Eng., Mechanical Design, Manufacturing, and Automation, Beijing University of Chemical Technology, Beijing, China. **GPA: 3.60/4.33.**

# 💻 Experience

- *Jun. 2024 - Sep. 2024*: **Hardware and Software Engineer**, State Grid Intelligence Technology Co., Ltd., Jinan, China. Worked on robot hardware/software architecture, sensor and actuator integration, RTOS communication, calibration, and system-level debugging.

# 📄 CV

- [Download my current CV](/Dong_CV.pdf)
