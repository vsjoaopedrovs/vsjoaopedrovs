<a href="https://github.com/vsjoaopedrovs/vsjoaopedrovs">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vsjoaopedrovs/vsjoaopedrovs/main/dark_mode.svg">
    <img alt="João Pedro Vieira Silveira's GitHub Profile README" src="https://raw.githubusercontent.com/vsjoaopedrovs/vsjoaopedrovs/main/light_mode.svg">
  </picture>
</a>

<h1 align="center">Hi 👋, I'm João Pedro</h1>
<h3 align="center">Robotics & Embedded Software Developer · Computer Vision · ROS 2</h3>

<p align="center">
  <a href="https://github.com/ByteVoltaMaze"><img src="https://img.shields.io/badge/ByteVolta-Team%20Captain-58A6FF?style=for-the-badge&logo=github&logoColor=white" alt="ByteVolta"/></a>
  <a href="https://www.youtube.com/@JoaoPedro-xg5hr"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"/></a>
  <a href="https://www.instagram.com/joaopvs09"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/></a>
  <!-- Adicione aqui quando quiser:
  <a href="https://www.linkedin.com/in/SEU-USUARIO"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:SEU-EMAIL"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  -->
</p>

---

### 🧭 About me

I'm a high-school student from **Fortaleza, Brazil** (Colégio Farias Brito) who builds autonomous robots end to end — from firmware and sensor fusion to computer vision, simulation and CAD.
I captain **[ByteVolta](https://github.com/ByteVoltaMaze)**, a RoboCupJunior **Rescue Maze** team that has been competing since 2021 and is now **3× consecutive Latin American champion** and a **top‑6 team at the RoboCup World Championship**.

- 🤖 Autonomous navigation on microcontrollers: **EKF localization**, **PID wall-following**, **DFS exploration + Dijkstra** path planning on **ESP32-P4 / FreeRTOS**
- 👁️ Embedded vision: CNN for victim recognition trained by me and deployed on an **OpenMV** camera
- 🧪 Digital twin in **ROS 2 Jazzy + Gazebo Harmonic** — URDF exported from Fusion 360, `ros2_control`, `slam_toolbox`, `robot_localization`
- ⚽ Currently designing a **RoboCupJunior Soccer Vision** robot (omni wheels, brushless dribbler, kicker, omnidirectional camera)
- 📚 I write technical material in Portuguese (LaTeX) and teach robotics programming (Arduino / ESP32 / C++)
- 🌏 Portuguese (native) · English · learning Mandarin 中文

---

### 🏆 Highlights

| | Competition | Result |
|:-:|---|---|
| 🥇 | **LARC** – Latin American Robotics Competition (Rescue Maze) | **3× consecutive champion** |
| 🌍 | **RoboCup 2026** – South Korea (Rescue Maze) | **6th place worldwide** |
| 💡 | **RoboCup 2026** – South Korea | **Outstanding Innovation Award** |
| 🤝 | **RoboCup 2026** – South Korea | **Community Award** |
| ✈️ | **RoboCup 2027** – Nuremberg, Germany | **Qualified** |
| 🥇 | **Super Times** | **2× champion** |
| 🇧🇷 | **RoboCup 2025** – Salvador, Brazil | World Championship participant |

---

### 🤖 Featured robot — ByteVolta Rescue Maze

<table>
<tr>
<td width="55%" align="center">
  <img src="assets/bytevolta-urdf.gif" alt="ByteVolta robot URDF render" width="100%"/>
  <br/>
  <sub>URDF exported from Fusion 360 and rendered from the ROS 2 description package</sub>
  <br/><br/>
  <a href="https://claude.ai/artifact/PUy9n5Kfp8jcsW3GTR8aP5"><img src="https://img.shields.io/badge/Interactive%203D%20viewer-Open-58A6FF?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Open interactive 3D viewer"/></a>
</td>
<td width="45%">

**Hardware**
- Waveshare **ESP32-P4** main controller
- **12× VL53L4CD** ToF sensors + **LiDAR**
- IMU, wheel encoders, floor color sensor
- **OpenMV** camera ×2 for victim detection
- Articulated rear axle, sliding bumper, dual drum **rescue-kit dispenser**

**Software**
- C++ / FreeRTOS firmware
- EKF (encoders + gyro) with wall-based correction
- DFS exploration · Dijkstra return-to-start
- Custom CNN (96×96 edge maps) on OpenMV, UART to ESP32
- ROS 2 workspace: description, simulation, state estimation, mapping, navigation, hardware & control packages (Docker)

</td>
</tr>
</table>

---

### 🛠️ Tech stack

**Robotics**
<br/>
<img src="https://img.shields.io/badge/ROS%202-22314E?style=for-the-badge&logo=ros&logoColor=white"/>
<img src="https://img.shields.io/badge/Gazebo-F58113?style=for-the-badge&logoColor=white"/>
<img src="https://img.shields.io/badge/RViz2-22314E?style=for-the-badge&logo=ros&logoColor=white"/>
<img src="https://img.shields.io/badge/URDF%20%2F%20Xacro-6E7681?style=for-the-badge&logoColor=white"/>
<img src="https://img.shields.io/badge/Autodesk%20Fusion-FF6A00?style=for-the-badge&logo=autodesk&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>

**Embedded & Electronics**
<br/>
<img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/Espressif%20ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/FreeRTOS-3DB54A?style=for-the-badge&logoColor=white"/>
<img src="https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white"/>
<img src="https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white"/>
<img src="https://img.shields.io/badge/PlatformIO-F5822A?style=for-the-badge&logo=platformio&logoColor=white"/>

**AI & Computer Vision**
<br/>
<img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54"/>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenMV-111111?style=for-the-badge&logoColor=white"/>
<img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>

**Tools**
<br/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white"/>
<img src="https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white"/>
<img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white"/>
<img src="https://img.shields.io/badge/3D%20Printing-Creality%20K1C-1F6FEB?style=for-the-badge&logoColor=white"/>

---

### 📌 Open-source projects

<p align="center">
  <a href="https://github.com/vsjoaopedrovs/PIDEasy"><img src="https://github-readme-stats.vercel.app/api/pin/?username=vsjoaopedrovs&repo=PIDEasy&theme=github_dark&hide_border=true" /></a>
  <a href="https://github.com/vsjoaopedrovs/Filters-library"><img src="https://github-readme-stats.vercel.app/api/pin/?username=vsjoaopedrovs&repo=Filters-library&theme=github_dark&hide_border=true" /></a>
  <a href="https://github.com/vsjoaopedrovs/CP-Programming"><img src="https://github-readme-stats.vercel.app/api/pin/?username=vsjoaopedrovs&repo=CP-Programming&theme=github_dark&hide_border=true" /></a>
  <a href="https://github.com/vsjoaopedrovs/BaratLine"><img src="https://github-readme-stats.vercel.app/api/pin/?username=vsjoaopedrovs&repo=BaratLine&theme=github_dark&hide_border=true" /></a>
</p>

---

### 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=vsjoaopedrovs&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=true&count_private=true" />
  <img height="165" src="https://streak-stats.demolab.com/?user=vsjoaopedrovs&theme=github-dark-blue&hide_border=true" />
</p>

<p align="center"><i>"Build it, break it, measure it, fix it."</i></p>
