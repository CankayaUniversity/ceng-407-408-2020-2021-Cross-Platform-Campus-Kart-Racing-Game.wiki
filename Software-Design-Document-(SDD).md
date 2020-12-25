<div id="toc_container">
<p class="toc_title">Table of Contents</p>
<ul class="toc_list">
  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#1introduction">1. INTRODUCTION</a>
  <ul>
    <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#11purpose">1.1 Purpose</a></li>
    <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#12scope">1.2 Scope of Project</a></li>
    <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#13glossary">1.3 Glossary</a></li>
    <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#14motivation">1.4 Motivation</a></li>
  </ul>
</li>
  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#2architectural-approach">2. ARCHITECTURAL APPROACH</a>
  <ul>
    <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#21simulation-design-approach">2.1 Simulation Design Approach</a></li>
        <ul>
        <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#211benefits-of-using-agile-method">2.1.1 Benefits of Using Agile Method</a></li>
        <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#212class-diagram">2.1.2 Class Diagram</a></li>
        </ul>
    <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#22architectural-estimated-work-patterns">2.2 Architectural Estimated Work Patterns</a></li>
        <ul>
        <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#221physics-and-movement">2.2.1 Physics and Movement</a></li>
        <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#222network-and-synchronization">2.2.2 Network and Synchronization</a></li>
        </ul>
  </ul>
</li>

  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#3use-case-realizations">3. USE CASE REALIZATIONS</a>
  <ul>
    <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#31brief-description-of-figure-6">3.1 Brief Description of Figure 6</a></li>
         <ul>
        <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#311gui-design">3.1.1 GUI Design</a></li>
        <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#312environment-design">3.1.2 Environment Design</a></li>
        <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#313racing-design">3.1.3 Racing Design</a></li>
        <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#314player-design">3.1.4 Player Design</a></li>
        </ul>
  </ul>
</li>
  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#4environment">4. ENVIRONMENT</a>
  <ul>
    <li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#41modelling-environment">4.1 Modelling Environment</a></li>
   
  </ul>
</li>
<li><a href="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Cross-Platform-Campus-Kart-Racing-Game/wiki/Software-Design-Document-(SDD)#5references">5. REFERENCES</a></li>
</ul>
</div>



<h1 align="center">
 Software Design Description<br>
for<br>
CAMPUS KART RACING GAME<br>
(CKRG)

# 1	INTRODUCTION

## 1.1	Purpose

The purpose of this Software Design Document is to provide detailed technical information about the project named Campus Kart Racing. In order to provide a better comprehension, this SDD includes various diagrams such as  UML diagram of the project, activity diagram and block diagram. 

## 1.2	Scope

This document contains details of CKRG.
Unity Game Engine is used to combine the game's physics, sound, artificial intelligence and game scenes. Unity is widely used because it offers many options such as low system requirements and physics calculations.[1] Unity uses the C# infrastructure as its coding language. It also offers cross-platform support. For these reasons, we chose Unity as the game engine.
We will be using 3Ds Max and Blender as 3D modeling tools. Blender is an open source 3D modeling tool that requires low system requirements and allows you to model in any category. 3Ds Max, on the other hand, is a powerful 3D modeling tool developed by Autodesk, one of the leading companies in the industry.
C # programming language will be used to create the script. C # is an object oriented programming language that offers a C-like experience developed by Microsoft.[2] 
We will use the Photon Network infrastructure that is compatible with Unity, as the game offers in multiplayer mode other than single player mode. Photon Network is used by over 500,000 developers because it is easy to implement, self-documented and partially free.

## 1.3	Glossary

<table style="width: 713px;">
<tbody>
<tr style="height: 23px;">
<td style="width: 83px; height: 23px;"><strong>Expression</strong></td>
<td style="width: 580px; height: 23px;"><strong>Meaning</strong></td>
</tr>
<tr style="height: 23px;">
<td style="width: 83px; height: 23px;"><strong>CKRG</strong></td>
<td style="width: 580px; height: 23px;">Campus Kart Racing Game</td>
</tr>
<tr style="height: 23px;">
<td style="width: 83px; height: 23px;"><strong>AI</strong></td>
<td style="width: 580px; height: 23px;">Artificial Intelligence</td>
</tr>
<tr style="height: 23px;">
<td style="width: 83px; height: 23px;"><strong>CPG</strong></td>
<td style="width: 580px; height: 23px;">Cross Platform Game</td>
</tr>
<tr style="height: 23px;">
<td style="width: 83px; height: 23px;"><strong>NPC</strong></td>
<td style="width: 580px; height: 23px;">Non Playable Character (Controlled by AI) </td>
</tr>
<tr style="height: 23px;">
<td style="width: 83px; height: 23px;"><strong>GUI</strong></td>
<td style="width: 580px; height: 23px;">Graphical User Interface</td>
</tr>
<tr style="height: 23px;">
<td style="width: 83px; height: 23px;"><strong>SDD</strong></td>
<td style="width: 580px; height: 23px;">Software Design Document</td>
</tr>
<tr style="height: 23px;">
<td style="width: 83px; height: 23px;"><strong>UML</strong></td>
<td style="width: 580px; height: 23px;">Unified Modelling Language (Used in Software Engineering)</td>
</tr>
<tr style="height: 23px;">
<td style="width: 83px; height: 23px;"><strong>PUN</strong></td>
<td style="width: 580px; height: 23px;">Photon Unity Networking </td>
</tr>
<tr style="height: 23px;">
<td style="width: 83px; height: 23px;"><strong>MP</strong></td>
<td style="width: 580px; height: 23px;">Multiplayer</td>
</tr>
<tr style="height: 23px;">
<td style="width: 83px; height: 23px;"><strong>OS</strong></td>
<td style="width: 580px; height: 23px;">Operating System</td>
</tr>
<tr style="height: 23px;">
<td style="width: 83px; height: 23px;"><strong>SP</strong></td>
<td style="width: 580px; height: 23px;">Single Player</td>
</tr>
<tr style="height: 23px;">
<td style="width: 83px; height: 23px;"><strong>OS</strong></td>
<td style="width: 580px; height: 23px;">Operating System</td>
</tr>
<tr style="height: 23px;">
<td style="width: 83px; height: 23px;"><strong>PC</strong></td>
<td style="width: 580px; height: 23px;">Personal Computer</td>
</tr>
</tbody>
</table>

## 1.4	Motivation

We are a group of seniors interested in gaming in the computer engineering department. As a group, our goal is to provide players with a playable, fun and competitive racing game experience. For this purpose, we chose Unity as the game engine we are familiar with as a group.We did research and purchased courses to make up for our shortcomings in racing game mechanics. We learn to use 3D modeling tools for designs. We are considering getting professional help in the points we are missing.

# 2	ARCHITECTURAL APPROACH

## 2.1	Simulation Design Approach

We used the Agile Management system in this project. In this form of project management, there is a continuous form of a gradual solution from the start date of the project instead of presenting the product after completion. In Agile system, projects are divided into smaller parts. It is then ranked according to importance. It is then delivered and checked in smaller weekly cycles called "Sprints." The goals are set by the group before the cycle begins. In some special cases the team must contact the customer directly and answer questions. Project workers and leaders can predict roughly how long the project will take. Feedback is received and recorded from the customer after each presentation and these notes can be used usefully in later stages. This system aims to continuously develop and improve the product.

<p align="center">
  <img  src="https://user-images.githubusercontent.com/72505613/103140176-b3f3dc80-46f4-11eb-8597-277339267a71.png">
</p>

### 2.1.1	Benefits of Using Agile Method


During the project, user participation is encouraged, making it easier to identify problems and make the experience more systematic for the team. There is feedback throughout the whole process, so progress is made.Thanks to this methodology, development is cared for from the very beginning of the project and major problems are avoided.

**Teamwork:** Team members work together. Everyone knows everyone's duty. The probability of problems is minimized.<br>
**Improvements:** Various improvements are continuously made and tested in cycles to reveal the final product.<br>
**Client Side:** A client is closely involved in development and can change requirements or accept the team's suggestions.<br>
**Distribution of Work:** The project consists of small cycles (Sprints).<br>
**Flexibility:** The scope of the project can be changed and transferred according to the client's request or variables. Flexibility can be provided according to feedback or other situations.<br>

Gantt charts are used to plan projects of all sizes and are a useful way to show what work is planned on a given day.

<p align="center">
  <img  src="https://user-images.githubusercontent.com/72505613/103140209-2369cc00-46f5-11eb-9e0b-2f90fecbcf76.png">
</p>

### 2.1.2	Class Diagram

<p align="center">
  <img  src="https://user-images.githubusercontent.com/72505613/103140223-39778c80-46f5-11eb-9858-8ea9dd97be64.png">
</p>

In the figure above, the connections between classes are shown clearly. But this shape does not meet every need. This diagram, which is currently prepared only to show the in-game racing dynamics, will change in future sprint meetings and will continue to be developed. The CGame class retains the main functions, while the map and coordinates classes control the location of the tool and work with the pathfinding algorithm. Highscore class keeps the high scores and rankings as can be predicted. 

## 2.2	Architectural Estimated Work Patterns

### 2.2.1	Physics and Movement

The physics of the car is calculated using three-dimensional vectors (Vector3 [3]) in
the CarController script. The physical attributes of the car are:

* Mass (float mass)
* Direction of movement and speed (Vector3 velocity)
* Position (Vector3 position)
* Forward (Vector3 forward)
* Upward (Vector3 upward)
A car also has some motion attributes. An AnimationCurve [4] is a curve that can be edited
directly in the graphic. The following are the car's motion attributes:

* Acceleration / backward acceleration (float acceleration / backAcceleration)
* Inertia of acceleration (AnimationCurve accelerationDrag)
* Acceleration of rotation (AnimationCurve torque)
* Inertia of rotation (float rotateDrage)

<p align="center">
  <img  src="https://user-images.githubusercontent.com/72505613/103140234-514f1080-46f5-11eb-8a92-5db211f1ea2c.png">
</p>

The calculation of the movement:
velocity + = InputY () * forward * acceleration * deltaTime (deltaTime is the time between
each frame, InputX () / InputY () is the horizontal / vertical input of the player between -1 and
AddTorque (InputX () * upward * torque.Evaluate (velocity.magnitude) * deltaTime)
(AddTorque () is a function that adds acceleration to the rotation of the car. Evaluate () takes
the value of the x-axis and returns the value of the y-axis of the curve. Magnitude is the length
of a vector)

<p align="center">
  <img  src="https://user-images.githubusercontent.com/72505613/103140261-96734280-46f5-11eb-8bb0-66243ff712e8.png">
</p>
Red: initially velocity, green: accelerationDrag, yellow: torque, purple: torqueDrag, blue: new
velocity
After each frame the friction is calculated:
Velocity * = (1-accelerationDrag.Evaluate (velocity.z)) * deltaTime
angularVelocity * = (1-rotateDrag) * deltaTime



### 2.2.2	Network and Synchronization

PUN is a Unity package for multiplayer games. Offering flexible matching, custom properties, fast and reliable connection, PUN is used by many developers.

<p align="center">
  <img  src="https://user-images.githubusercontent.com/72505613/103140280-b86cc500-46f5-11eb-85d4-e6facce259ed.jpg">
</p>

Players connect to the server and start exchanging data. This data can be data such as the speed, location, color of the player. 
The master server is a server set up for each game on the PUN system. Players can connect to this main server and can open, list and join rooms as desired. In our game, each room will represent a race.

<p align="center">
  <img  src="https://user-images.githubusercontent.com/72505613/103140290-ce7a8580-46f5-11eb-980b-d2d235d5eb5a.jpg">
</p>


# 3. USE CASE REALIZATIONS	

<p align="center">
  <img  src="https://user-images.githubusercontent.com/72505613/103140299-e520dc80-46f5-11eb-8637-76809a72cda3.png">
</p>

## 3.1	Brief Description of Figure 6

The game consists of four main components. These are indicated in Figure 6.

### 3.1.1	GUI Design

GUI design is the main layer that provides the connection between the player and the game. The player uses the other components of the game with gui interaction.All players can access other systems from the main menu. The main menu is divided into five sub-menus. These are single player play, multiplayer play, customization, settings and exit buttons. The player can customize her vehicle in the customization system, and set her game to her own system on the settings screen.

### 3.1.2	Environment Design

Environment Design is the racing area where the race will take place. It includes the campus (Çankaya University) area, which is the main element of our game. It also includes many racing objects such as start / finish line, direction signs. Finally, if the player chooses to play in single player mode, it will also include NPC vehicles driven by AI.

### 3.1.3	Racing Design

Racing design is a system that includes the players' ranking, race times and race results.

### 3.1.4	Player Design

It is the section that contains the main mechanics of the player. Vehicle motion system, network system and customization systems are included in this field.

# 4	ENVIRONMENT

## 4.1	Modelling Environment

In this project, tools such as Blender and 3Ds Max were used to model the racing area. The polygon numbers of the models were tried to be kept as low as possible. Because the fewer polygons on the screen, the shorter it will take for the game engine to render the models. This means an increase in performance and FPS for the game. As mobile devices are not as powerful as computers today, it is very important to keep in-game performance as high as possible. We will use Blender and 3Ds Max modeling software to model a realistic environment such as cars, homes, barriers, map, level design, and other stuff.
In addition, another factor that makes a game look realistic is lighting. Skybox will be used for a realistic sky view in the game. Skybox method is to combine six different photos in skybox system to obtain a cuboid shape.

<p align="center">
  <img  src="https://user-images.githubusercontent.com/72505613/103140345-9293f000-46f6-11eb-8334-1c532364eece.jpg">
</p>


Baked lighting system, which is better in terms of project performance, was used. Baked Lighting system, a light setting is made according to the positions of static (non-moving) objects in the scene and recorded according to these settings. In this way, the game engine memorizes the lighting and does not consume additional power for the lighting. This improves game performance.
The following objects are the  design object samples from our game:

<p align="center">
  <img  src="https://user-images.githubusercontent.com/72505613/103140320-22856a00-46f6-11eb-8161-82e1c7dcbee2.jpg">
</p>

<p align="center">
  <img  src="https://user-images.githubusercontent.com/72505613/103140327-3204b300-46f6-11eb-8a04-1948ac2cd9c8.jpg">
</p>


# 5	REFERENCES

[1] U. Technologies, “Unity User Manual (2019.4 LTS),” Unity. [Online]. Available:
https://docs.unity3d.com/Manual/. [Accessed: 25-Dec-2020].<br>
[2] “C Sharp (programming language),” Wikipedia, 04-Dec-2020. [Online]. Available:
https://en.wikipedia.org/wiki/C_Sharp_(programming_language). [Accessed:
25-Dec-2020].<br>
[3] U. Technologies, “Vector3,” Unity. [Online]. Available:
https://docs.unity3d.com/ScriptReference/Vector3.html. [Accessed: 25-Dec-2020].<br>
[4] U. Technologies, “AnimationCurve,” Unity. [Online]. Available:
https://docs.unity3d.com/ScriptReference/AnimationCurve.html. [Accessed: 25-Dec-2020].<br>

