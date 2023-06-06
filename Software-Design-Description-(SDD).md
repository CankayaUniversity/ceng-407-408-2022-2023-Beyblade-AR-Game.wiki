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

In this project, our aim is to revive and develop the nostalgic Beyblade game with artificial intelligence and multiplayer using augmented reality. This strategic game will bring people of all ages back to the past and offer a competitive game experience. While doing the project, we design it to meet various software requirements such as Artificial Intelligence, Game Engine Physics and Augmented Reality for our game. In single-game mode, the user plays against the AI, and the AI uses damage against the user according to the user's skill usage or at his own will. In multiplayer mode, people launch their Beyblades and fight in real-time. This SDD document contains arcihtectural and user interface design.

## Scope of the Project

In our project, it is aimed to develop the strategic Beyblade game played on the arena, which we place on a 3D virtual plane integrated into the real world. Our project can be played both in single and multiplayer. In the single-player game, the difficulty of the game can be adjusted so that the artificial intelligence will fight the user accordingly. The AI ​​will use damage against the user according to the user's skill usage or at his own will. In multiplayer, players will be able to join the same lobby and play against each other. We will combine multiple engineering disciplines to address these applications. Since our game has both single and multiplayer features, we will learn the use of artificial intelligence and networking for game engines. We will use the Unity artificial intelligence library and algorithms when designing the opponent's brain, and we will use the Unity Photon Network tool and algorithms for multi-game lobbies and connections. Our target audience in this project is those who are interested in the world of augmented reality and metaverse and also want to have a strategic gaming experience. Thanks to the user-based design principles, people will enjoy playing the game without any difficulties from the moment they enter the game.

## Glossary (Definitions, Acronyms, and Abbreviations)

| Term | Definition |
| --- | --- |
| Player | The person who plays the game. |
| Unity 3D | A cross-platform game engine developed by Unity Technologies. |
| C# | It is a widely used programming language for website applications, desktop applications, and game creation in general. |
| Augmented Reality (AR) | It is the manipulation and augmentation of reality by the computer. |
| Singleplayer | A game mode in which only one player plays the game. |
| Multiplayer | A game mode in which many players play the game. |
| Artificial Intelligence (AI) | The ability of a computer or computer-controlled robot to perform tasks often associated with intelligent beings. |
| Game Engine | Software framework designed for the development of video games. |
| Agile Software | It is a specific approach to project management used in software development. |

## Overview of This Document

The document consists of 3 main titles.

* The first title gives information about the architecrural design, such as technology used, activity and class diagrams.

* The second title contains user interface design.

* The last title contains requirement matrix.

## Motivation

We are a group of senior students in the computer engineering department that are enthusiastic in gaming and augmented reality technology. For a deeper grasp of the gaming industry, our crew has attended online courses on creative game creation and reviewed documentation. Our goal was to bring together artificial intelligence, augmented reality, and gaming. To create our project, we have decided to use the Unity game engine, with which all of the group members are already familiar or have an interest. We have obtained augmented reality technology, and we will use Intellij with VS Code as the editor.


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
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Beyblade-AR-Game/assets/104914332/65728bc7-ae6d-4b3a-b7fb-fecced1a14bc)


### Sequence Diagram
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Beyblade-AR-Game/assets/104914332/3ec39ae3-90f0-4fbd-bc9b-2210bc08445a)




## User Interface Design
---

In this section, we will state our designs for possible use cases and explain what features are included for each UI screen.

---

### Home Page
![image](https://user-images.githubusercontent.com/57298922/210175176-240ed1c3-c40e-458d-8133-35654b4f1de3.png)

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

### Adjustment Page 
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Beyblade-AR-Game/assets/57298922/b8bf5441-781b-40a7-b58a-3b7d34547fb7)

Users place the arena by making adjustments.

---

### Game Searching Page
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Beyblade-AR-Game/assets/57298922/42528698-57d2-43c4-a799-6a597969c5e7)

Users enter a random room to play the game with other players.

---

### Gameplay
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Beyblade-AR-Game/assets/57298922/92123e8a-83c7-4cd0-90bd-651f02e012f1)

This is an image of in-game. User can make their Beyblade move with Joystick.

---


### End of the Game / Results Page
![image](https://user-images.githubusercontent.com/57298922/209475342-48312773-3e1b-4129-9602-e968c39e9a59.png)

Screen showing in-game score data and a replay button when the player or players' game is over

---



