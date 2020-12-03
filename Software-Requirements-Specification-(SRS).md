
# 1. INTRODUCTION

The following subsections are an overview of the entire Software Requirements Specification (SRS) document.

## 1.1 Purpose

This document provides the technical description of all software requirements of CAMPUS KART RACING GAME (CKRG).
It also includes definitions of all functions that run on CKRG, specific requirements, limitations, user characteristics.

## 1.2 Scope of Project

CKRG is a cross-platform racing game with single player and multiplayer modes. The aim of the project is to provide a competitive racing experience among players. Players can join the game on mobile and computer. Also players can compete against artificial intelligence in single player mode or they can compete with other players in multiplayer mode if they wish.

## 1.3 Glossary



## 1.4 Overview of Document

This document gives a general description of CKRG. Also, this document is prepared in accordance with the IEEE Std. 830-1998, IEEE Recommended Practice for Software Requirements Specifications. [1]
This SRS document of our project consists of 7 sections. In the first part, there is general introduction information of the project. Overall description section is the 2nd section. Detailed explanations about artificial intelligence can be found in section 3. In 4 chapters, the requirements required for this project are explained clearly. Project planning and references information is at the end of the document.

# 2. OVERALL DESCRIPTION

This part defines the general factors that affect the CKRG and its requirements. To simply make it more understandable. 
	
## 2.1 Product Perspective

CKRG is a cross-platform racing game developed with the Unity game engine. The game consists of two modes. These are the single player mode that competes against artificial intelligence. The second mode is the multiplayer racing mode where you can compete with real players. The user uses kart type vehicles. And it can use customizations such as adding new parts and changing colors as desired.
	
## 2.2 Memory Constraints

Devices must have and have at least 512MB of RAM.
		
## 2.3 Product Functions

	
## 2.4 User Characteristics

The user who has knowledge about mobile or computer games should also know the English language.
	
## 2.5 Constraints

In this project, requires minimum Android 4. 4+ for mobile devices, Windows 7 and higher for personal computers. Also, an internet connection is required for multiplayer mode.
	
## 2.6 Assumptions and Dependencies

Server that can run on more than 1000 people or less than can be used in the project.More race environments can be added to the project.The game may be supported by other devices.These devices may be tablets,game consoles.
	
# 3. ARTIFICIAL INTELLIGENCE	

## 3.1 Introduction	
## 3.2 Non Playable Characters	
## 3.3 NPC Interaction with Players
## 3.4 Pathfinding
## 3.5 Improvements and Additional Details
# 4. SPECIFICATION OF REQUIREMENTS
## 4.1 External Interface Requirements
### 4.1.1 User Interfaces

The user interface will be worked on Windows and Android operating systems.

### 4.1.2 Hardware Interfaces

Minimum system requirements that can run the game:
1. Graphic processor supporting minimum OPENGL ES 2.0 or higher for mobile devices.
2. Graphics processor that supports minimum DirectX 9.0 and higher for personal computers.

### 4.1.3 Software Interfaces

Since this application is a cross platform application, it will need an Android version 4.4 or higher or  Windows 7 or higher version.

### 4.1.4 Communications Interfaces

Wired or wireless internet connection is required for multiplayer game mode.

### 4.1.5 Performance Requirements

At least 30 FPS is aimed for a smooth gaming experience. Also, for a competitive multiplayer mode, the internet ping values should be below 100.

## 4.2 Software System Attributes
### 4.2.1 Portability

* The game has been developed for Windows and Android operating systems.
* The game supports both 32 and 64 bit processor architecture.

### 4.2.2 Performance

* The game frame rate must be 30 frames per second.
* Instead of real time lighting system, baked lighting system should be used.
* Objects outside the camera angle should not be rendered.
* Level of detail of objects should be changed according to distance between object and the participant.

### 4.2.3 Usability

When a player will open the game, he/she will see a simple interface. The game is easy-to-use.

### 4.2.4 Adaptability

The game can be played on computers and smartphones only.

### 4.2.5 Safety Requirements

Playing games for a long time (looking at the screen) can cause illness such as eye strain.

# 5. PLANNING

The following sections give information about this project planning.

## 5.1 Team Structure

The four members of the CKRG team are Buğra Doğan, Esra Şahin, Ozan Çetiner and Cem Altunbulduk.

## 5.2 Estimation


## 5.3 Process Model

We chose to work with the agile method which is one of the project management methodologies for our CKRG game project. The necessary elements for our CKRG project (regular adaptation to changing conditions and even late changes in requirements are welcomed), the most convenient method is the agile method.


Agile method is the general name for the iterative software development method which anticipates continuous development and testing activities throughout the software life cycle. These iterative steps are plan, design, develop, test and release. 

# 6. CONCLUSION

In this software requirement specification document, all the required software requirement analysis, used systems and details of the project named CKRG are explained. Detailed functional and non-functional requirements, system, user, software and hardware interfaces, artificial intelligence are explained in detail. This SRS document will be a guide for the SDD document to be developed. 

# 7. REFERENCES

 [1] IEEE Std 830-1998, IEEE Recommended Practice for Software Requirements
Specifications.




