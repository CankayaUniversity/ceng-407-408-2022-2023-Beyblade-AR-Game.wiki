# Software Design Description (SDD)

---

| Ahmet Faruk İLOĞLU, Ayşe ÖZTAN, Doğa DÜZGÖL, Egemen CENGİZ, Erce ALTUN |
|---|
| Department of Computer Engineering, Çankaya University |

---

# Introduction
---
Strategy games or strategy games are games in which the casual and often autonomous decision-making skills of the player are of great importance in determining the outcome. Almost all strategy games require an internal decision-tree style of thinking and usually a very high level of situational awareness. Strategy games are also considered descendants of war games and define strategy in terms of the context of war, although this is more partisan. The definition of a strategy game in its cultural context belongs to a tradition that goes back to war games, involves more strategy than the average video game, incorporates the conventions of a particular game, and is represented by a particular community. should be a game. Strategy games use systems powered by artificial intelligence. That's why game manufacturers use artificial intelligence algorithms that can act in the most realistic way in this game genre. Our project will be to play the strategic augmented reality game. In this part of the report, we explained our purpose, the scope of our project, target audience characteristics, glossary, and finally an overview of our SDD document.

## Purpose of This Document

## Scope of the Project

## Glossary (Definitions, Acronyms, and Abbreviations)

## Overview of This Document

## Motivation

# System Design
---

## Architectural Design

### Technologies Used

- Unity Engine version 2021.3.12. 
- Jetbrains Rider IDE version 2022.2.3. We use Jetbrains Rider to be able to run our code on our game project.
- C#. We use C# programming language for many mechanisms and workflow operations in our system.
- ARCore / ARKit Framework for implementing Augmented Reality.


### Activity Diagram
![Sdd-ActivityDiagram](https://user-images.githubusercontent.com/79864499/209709019-515a5865-9a6f-4b66-84b3-5dd747bab7ad.jpg)


### Class Diagram
![image](https://user-images.githubusercontent.com/57298922/209473874-957a16c5-e5c8-41dc-9b21-d4a00f618a93.png)


## User Interface Design
---

In this section, we will state our designs for possible use cases and explain what features are included for each UI screen.

---

### Home Page
![image](https://user-images.githubusercontent.com/57298922/209474914-8c2709cc-6908-49e4-886e-f2917a156954.png)

---

### Login Page
![image](https://user-images.githubusercontent.com/57298922/209474328-c742458b-cbb4-48c2-b91c-16f4dac1fd7c.png)

The user enters the user name specific to the game, if there is no username of the same name in the database, the user enters the room.

---
### Lobby Page
![image](https://user-images.githubusercontent.com/57298922/209474048-d6923d9e-0313-4a0f-aa5b-520f0a26f872.png)

In order to run single and multiplayer modes in our project, the user must choose which mode BeybladeAR will work in. Therefore, on the main page, we ask the user to choose a mode, single-player or multiplayer. Selecting any of these options will change the screen to one of the following screens.

---

### Mode Selection
![image](https://user-images.githubusercontent.com/57298922/209475575-9c8b2c9f-78d2-44d4-a149-8ff3abc97e13.png)

---

### Singleplayer AI Difficulty Selection
![image](https://user-images.githubusercontent.com/57298922/209476195-d7ceb886-3b28-4047-b752-f163ab466427.png)

Users choose according to the difficulty level.

---

### Connection Status Page (Multiplayer)
![image](https://user-images.githubusercontent.com/57298922/209474351-749ae4c7-9392-4d3a-9d88-9ab38f171d7f.png)

![image](https://user-images.githubusercontent.com/57298922/209474607-3086751e-4aeb-4112-ba1e-c0cea7c473a2.png)

After the user selects the multiplayer mode and enters the user name, they are directed to the connection screen. If the user successfully connects to Photon servers, the login page below opens.

---

### Beyblade Selection
![image](https://user-images.githubusercontent.com/57298922/209653405-4c5a5242-ec58-43e2-8c46-91af9235745b.png)

Users choose from the Beyblades on the screen.

---

### Joining Rooms (Multiplayer)
![image](https://user-images.githubusercontent.com/57298922/209475042-10d419c7-81d9-4be1-b7b4-2f65422c88b3.png)

After the user connects to the server, s/he is automatically directed to one of the rooms.

---

### End of the Game / Results Page
![image](https://user-images.githubusercontent.com/57298922/209475342-48312773-3e1b-4129-9602-e968c39e9a59.png)

Screen showing in-game score data and a replay button when the player or players' game is over

---

# Requirements Matrix
---

# References
---



