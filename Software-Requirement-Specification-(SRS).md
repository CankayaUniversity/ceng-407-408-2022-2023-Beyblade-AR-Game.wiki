# Software Requirement Specification (SRS)

---

| Doğa DÜZGÖL, Ahmet Faruk İLOĞLU, Ayşe ÖZTAN, Egemen CENGİZ, Erce ALTUN|
|---|
| Department of Computer Engineering, Çankaya University |

---

# INTRODUCTION

Strategy games or strategy games are games in which the casual and often autonomous decision-making skills of the player are of great importance in determining the outcome. Almost all strategy games require an internal decision-tree style of thinking and usually a very high level of situational awareness. Strategy games are also considered descendants of war games and define strategy in terms of the context of war, although this is more partisan. The definition of a strategy game in its cultural context belongs to a tradition that goes back to war games, involves more strategy than the average video game, incorporates the conventions of a particular game, and is represented by a particular community. should be a game.[1] Strategy games use systems powered by artificial intelligence. That's why game manufacturers use artificial intelligence algorithms that can act in the most realistic way in this game genre. Our project will be to play the strategic augmented reality game. In this part of the report, we explained our purpose, the scope of our project, target audience characteristics, glossary, and finally an overview of our SRS document.

## Purpose of This Document

In this project, our aim is to revive and develop the nostalgic Beyblade game with artificial intelligence and multiplayer using augmented reality. This strategic game will bring people of all ages back to the past and offer a competitive game experience. While doing the project, we design it to meet various software requirements such as Artificial Intelligence, Game Engine Physics and Augmented Reality for our game. In single-game mode, the user plays against the AI, and the AI uses damage against the user according to the user's skill usage or at his own will. In multiplayer mode, people launch their Beyblades and fight in real-time. This SRS document contains the project requirements and the Software Requirements Specification for the autonomous vehicle mission.

## Scope of the Project

In our project, it is aimed to develop the strategic Beyblade game played on the arena, which we place on a 3D virtual plane integrated into the real world. Our project can be played both in single and multiplayer. In the single-player game, the difficulty of the game can be adjusted so that the artificial intelligence will fight the user accordingly. The AI ​​will use damage against the user according to the user's skill usage or at his own will. In multiplayer, players will be able to join the same lobby and play against each other. We will combine multiple engineering disciplines to address these applications. Since our game has both single and multiplayer features, we will learn the use of artificial intelligence and networking for game engines. We will use the Unity artificial intelligence library and algorithms when designing the opponent's brain, and we will use the Unity Photon Network tool and algorithms for multi-game lobbies and connections. Our target audience in this project is those who are interested in the world of augmented reality and metaverse and also want to have a strategic gaming experience. Thanks to the user-based design principles, people will enjoy playing the game without any difficulties from the moment they enter the game.

## Glossary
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



## References 
We used IEEE Std 830™-1998(R2009) Recommended Practice for Software Requirements Specifications.

## Overview of Document
The document consists of 3 main titles.
- The first title gives information about the document, such as the articles used as references and the terms used in the article.
- The second title introduces the system. Function properties used, user classes characteristics, and requirements for creating the system.
- The last title gives a detailed introduction to the requirements, such as the interface requirements used and the explanation of the requirements in detail.

---


# OVERALL DESCRIPTION 
This part will clarify of the principal aspect of Beyblade Augmented Reality system and necessities.

## Product Perspective
Our system includes multiple software subsystems. We also used multiple computer engineering disciplines as we aimed to promote our system as a product. On the other hand, our project includes 4 main computer science concepts: augmented reality algorithms that detect 3D environment, artificial intelligence algorithms, network algorithms and advanced C# game algorithms. We will use the C# programming language for these techniques. Also, there are different tools and IDEs used for the development process. In this section, we have summarized which features are included in the software.
Our Beyblade AR project is divided into two parts: single player mode and multiplayer mode.

Single player mode is a mode in which the player chooses the opponent's strength from the game difficulty selections and fights against artificial intelligence. Both players (user and AI) can use abilities and apply a strategic path.

Multiplayer mode is a mode where people enter a virtual room and play in real time.

### Development Methodology

The project was to be developed using Scrum, an agile software development methodology. Scrum is incremental and iterative. In Scrum, major work is divided into sprints and must be completed within a specific time period (average 30 days). Since Scrum is an agile development methodology, each sprint should have the same iteration length. Each sprint contains tasks with their own story points and risk points. The development team should meet every morning for up to 15 minutes. Scrum has his three main roles: Product Owner, Scrum Master and Development Team. The Product Owner is the person who provides the requirements and the Scrum Master is the person who leads the development team. A development team is a group of developers working on a project as planned. Scrum has several advantages. The first advantage is that short sprints and continuous feedback make it easier to manage change. Another advantage is that the morning meeting allows us to resolve issues quickly. It also allows us to produce quality products within the planned time.

|Sprint 1|Sprint 2|Sprint 3|
|---|---|---|
|1. Getting Beyblade Models| 1. Creating Multiplayer Environment | 1. GUI Design |
|1.1 Arena Model Adjustment|  1.1 Importing Photon Unity Networking Tool for Multiplayer | 1.1 Progress Bar |
|1.2 Beyblade Models' Adjustment| 1.2 Testing of Photon Servers (Without Any Script Changes) | 1.2 Options Panel |
|2. Creating Scenario| 2. Networking Scripting | 1.3 Login Panel / Main Page |
|3. Scripting of Beyblade Movement| 3. UI Design of Matchmaking | 2. Creating Scenes |
|4. Testing of Beyblade Movement| 4. Testing of Multiplayer Environment and Photon Servers (With Script Changes) | 3. Testing |




## User Characteristic

### Players

1. Players must have a smartphone.

2. Players should make sure their smartphones comply with the system requirements.

3. The player must be able to read and understand the English language at a certain level.

4. Players need to know the use of smartphones to a certain extent and log in to the application.

### System

1. The system starts the game when the player enters the game.

2. When the player wants to change anything in the settings, the system adjusts the game according to the player's wishes.

3. When the player wants to play multiplayer, it finds the opponent player in the background and starts the match.

4. When the player wants to exit the game, it removes all the load on the system.


# REQUIREMENTS SPECIFICATION
## External Interface Requirements

###  User Interfaces
###  Hardware Interfaces
###  Software Interfaces
###  Communication Interfaces

# Functional Requirements

### Start/Exit Game Use Case

![image](https://user-images.githubusercontent.com/79843895/205492609-6451df99-dc3c-4245-b523-0a1e1174d830.png)

**Brief Description:** This use case shows the game entry and exit use case. If the player downloads the game to his/her phone from the Appstore or Google Play, he/she can open the game by clicking the game icon on the main menu of the phone. The player may or may not choose to play at his discretion. To leave the game, the player must click on the 'Exit' button.

**Initial Step by Step Description:**

| Use Case Name  | Start and Exit Game |
| Use Case Number | UC 1 |
| Actors  | Players  |
| Overview | This use case captures a player of the system enters the game and exists.|
| Pre-Condition| The player should have smart phone and download the game.|
| Post Condition | The player logs in and out of game.|
| Main Flow |
|1- The player clicks on the game downloaded from Appstore or Google Play via the main menu. (A1)|
| Pre-Condition| The player should have smart phone and download the game.|


Typical Flow Description:

Pre-Condition: The player should have smart phone and download the game.

Post Condition: The player logs in and out of game.

**Main Flow**

1- The player clicks on the game downloaded from Appstore or Google Play via the main menu. (A1)

2- The player clicks the ‘Start Game’ button. (A2)

3- After the round has finished, player clicks the ’Exit ’ button. (A3)

**Alternative Flow Description**

* A1- If the player did not download the game, he/she must download it first.

* A2- The player clicks on exit button directly.

* A3.1- The player continue with ‘Start Game’ button.

* A3.2- If the player wants the quit before the round has finished, he/she clicks ‘Options’ button and chose to exit the game or he/she chooses not to play at all and directly exit.


### Login and Register Game Use Case
![image](https://user-images.githubusercontent.com/79843895/205493307-d99f27b4-1edd-4a9c-9581-376f1f741dd5.png)
**Brief Description:** This use case shows register and login to the system. The player has to register first and then login into his/her account which will be saved by the system.

**Initial Step by Step Description:**

Use Case Name : Login & Register the Game

Use Case Number : UC2

Authors : Doğa Düzgöl, Ayşe Öztan, Ahmet Faruk İloğlu, Erce Altun,Egemen Cengiz

Actors: Players

Overview: This use case captures a player of the system registers and logs the system

Related Use Cases: 

Typical Flow Description:

Pre-Condition: The player should have smart phone and download the game.

Post Condition: The player registers and logs in the game.

**Main Flow**

1-The player clicks on the game downloaded from Appstore or Google Play via the main menu. (A1)

2-The player fills in the blank settings to enter his/her own information and create password. (A2)

3-After system admin authenticates the account, player can login to the game with e-mail address and password. (A3)

4-The system automatically saves account and make account stayed in.(A4)

**Alternative Flow Description**

* A1- If the player did not download the game, he/she must download it first.

* A2- If player enters his/her wrong email address, the system asks for valid e-mail address again.

* A3.1- If player enters wrong information ,the system asks again for information.

* A3.2- If player forgets password ,clicks ‘Forget Password’ button.

* A4- If the player wants change his/her login information or log out, can change it from options ‘Account Settings’.

### Game Playing Use Case
![image](https://user-images.githubusercontent.com/79843895/207248781-621e16cc-5f74-4976-b3f8-e49926ff354f.png)




**Brief Description:** This use case shows single player game mode. In this game mode, the player who has downloaded the game enters the game and clicks the 'Start Game' button, which belongs to the single-player mode. Before starting the game, he/she chooses 'noob' and 'pro' game difficulty modes. When he starts the game, the player chooses the Beyblade that suits his/her skills. In the game, the player can use the abilities according to his needs and see the game score shown by the system. After the game is completed, the winner is given to the screen. The player can log out or continue with a new game again.

**Initial Step by Step Description:**

Use Case Name : Single Player Mode

Use Case Number : UC3

Authors : Doğa Düzgöl, Ayşe Öztan, Ahmet Faruk İloğlu, Erce Altun,Egemen Cengiz

Actors: Players, AI

Overview: This use case captures a player of the system enters and plays the game.

Related Use Cases: Select Difficulty, Select Skills

Typical Flow Description:

Pre-Condition: The player should have smart phone and download the game.

Post Condition: The player plays the game.

**Main Flow**

1-The player clicks on the game downloaded from Appstore or Google Play via the main menu. (A1)

2-The player clicks the ‘Play Game’ button. (A2)

3-The player selects ‘Single Player Mode’.

3-The player selects game difficulty level. (A3)

4-The player selects the Beyblade according to his/her needs.

5-The player starts the game with ‘ Throwing Beyblade’.

6-While player is playing the game, he/she can select the skills which needed in game. (A4)

7-After the round has finished, the system shows winner via ‘Scoreboard’.(A5)

8- Player clicks the ‘Exit‘ button. (A6)

**Alternative Flow Description**
* A1- If the player did not download the game, he/she must download it first.
* A2- The player clicks on exit button directly.
* A3.1- The player selects the level as “Noob” for easier game.
* A3.2- The player selects the level as “Pro” for harder game.
* A4- The player prefers not to use any skills.
* A5- The player exits before round has finished from ‘Options’ menu.
* A6- The player can continue with ‘Start Game’ button.

### Multiplayer Mode Use Case


**Brief Description:** This use case show multiplayer game mode.In this game mode, the player who has downloaded the game enters the game and clicks the 'Join Room' button belonging to the multiplayer mode. When the player is ready to enter the game, he/she clicks the "I am ready to play" button or returns with the "Back" button if he/she is not ready. When the player starts the game, he/she chooses the Beyblade that suits him/her needs. In the game, they can use their abilities according to their needs and see the game score shown by the system. At the same time, they can send messages to each other with the opposing opponent. After the game is completed, the winner is given to the screen. The player can log out or continue with a new game again.

**Initial Step by Step Description:**

Use Case Name : Multi Player Mode

Use Case Number : UC4

Authors : Doğa Düzgöl, Ayşe Öztan, Ahmet Faruk İloğlu, Erce Altun,Egemen Cengiz

Actors: Players

Overview: This use case captures a player of the system enters and plays the game with other players.

Related Use Cases: Select Difficulty, Select Skills

Typical Flow Description:

Pre-Condition: The player should have smart phone and download the game.

Post Condition: The player plays the game.

**Main Flow**

1-The player clicks on the game downloaded from Appstore or Google Play via the main menu. (A1)

2-The player clicks the ‘Play Game’ button. (A2)

3-The player selects ‘Multiplayer Mode’.

3-The player selects the room.(A3)

4-The player clicks “I am ready to play” button.(A4)

5-In the playroom, the screen that allows users to send messages to each other appears.(A5)

6-The player selects the Beyblade.

7-The player throws the Beyblade.

8-While player playing the game, he/she can select the skills which needed. (A6)

9-After the round has finished, the system shows winner. (A7)

10-The player clicks the ’Exit Room’ button. (A8)

**Alternative Flow Description**

* A1- If the player did not download the game, he/she must download it first.

* A2- The player clicks on exit button directly.

* A3- If the player do not want to select room, system assign room for user.

* A4- The player press “Back” button to not to play.

* A5- Players prefer not to use chat feature.

* A6- The player prefer not to use any skills.

* A7- The player exits before round has finished from ‘Options’ menu.

* A8- The players continues with ‘Start Game’ button.



### Select Level Use Case
![image](https://user-images.githubusercontent.com/79843895/205494996-2cf47751-27ac-46dd-bfba-5a0ecc60e47b.png)

**Brief Description:** This use case shows selecting level of game difficulty. In this game mode, the player who has entered the game, can select game level according to his/her ability or what they want.

**Initial Step by Step Description:**

Use Case Name : Select Level 

Use Case Number : UC5

Authors : Doğa Düzgöl, Ayşe Öztan, Ahmet Faruk İloğlu, Erce Altun,Egemen Cengiz

Actors: Players, AI

Overview: This use case captures a player of the system chooses the difficulty of game.

Related Use Cases: Single Mode Player, Multiplayer Mode

Typical Flow Description:

Pre-Condition: The player must be entered the ‘Single Player Mode’.

Post Condition: The player selects the level of the game.

**Main Flow**

1-The player selects game difficulty level. (A1)

2-The player completes selecting level of the game difficulty.

**Alternative Flow Description**

* A1.1- The player selects the level as “Noob” for easier game.

* A1.2- The player selects the level as “Pro” for harder game.

### Select Skills Use Case

![image](https://user-images.githubusercontent.com/79843895/205495405-24cf5d23-2c8f-404a-97d7-c35b1568696a.png)

**Brief Description:** This use case shows the selecting skills.In this game mode, the player who has started to play the game can attack enemy or defense his/her Beyblade with skills. There is four different skills which provide speed boost, shield and heal for player’s Beyblade and one for blocking the skill from enemy.

**Initial Step by Step Description:**

Use Case Name : Select Skills 

Use Case Number : UC6

Authors : Doğa Düzgöl, Ayşe Öztan, Ahmet Faruk İloğlu, Erce Altun,Egemen Cengiz

Actors: Players, AI

Overview: This use case captures a player of the system chooses the difficulty of game.

Related Use Cases: Single Mode Player, Multiplayer Mode

Typical Flow Description:

Pre-Condition: The player must be started the game.

Post Condition: The player selects the skills to use in the game.

**Main Flow**

1-The player can choose the skill according to his/her needs in the game.

**Alternative Flow Description**
* A1.1- The player selects the level as “Speed Boost” for boosting his/her speed in game.

* A1.2- The player selects the level as “Shield” for protect his/her Beyblade from attacks from AI or other attackers’ skills.

* A1.3- The player selects the level as “Retarder” for decreasing the speed of enemy Beyblade.

* A1.4- The player selects the level as “Heal” for increasing Beyblade’s health.


### Option Use Case
![image](https://user-images.githubusercontent.com/79843895/205495592-a1bd4c7c-6e2b-4991-a45e-5eb76876d03c.png)

**Brief Description:** This use case shows option menu  diagram. When players entered the game or staying in game lobby, he/she can display the options menu. The player can execute functions of  continue, audio settings, graphic settings, account settings or return back to main menu and exit game according to their needs.

**Initial Step by Step Description:**

Use Case Name : Option

Use Case Number : UC7

Authors : Doğa Düzgöl, Ayşe Öztan, Ahmet Faruk İloğlu, Erce Altun,Egemen Cengiz

Actors: Players

Overview: This use case captures a player of the system changes the game settings.

Related Use Cases: 

Typical Flow Description:

Pre-Condition: The player should have smart phone and download the game.

Post Condition: The player changes the settings.

**Main Flow**

1-The player clicks on the game downloaded from Appstore or Google Play via the main menu. (A1)

2-The player clicks the ‘Options’ button. 

3-The player chooses to continue to exit options menu.

4-The player clicks ‘Audio Settings’ to adjust the game volume and increase or decrease the game volume. (A2)

5-The player clicks ‘Account Settings’ to log out or change login information.

6- The player clicks ‘Graphic Settings’ to adjust the graphic settings and set higher or lower resolution. (A3)

7- The player clicks ‘Return to Main Menu‘ exit from game and go back to main menu.

8-The player exits the game.(A4)

**Alternative Flow Description**

* A1- If the player did not download the game, he/she must download it first.

* A2.1- The player increases volume of the game by selecting “+” button.

* A2.2- The player decreases volume of the game by selecting “-” button.

* A2.3- The player chooses to do not make any change and press ‘ Back’ button and go back.

* A3.1- The player selects resolution of the game as “Higher”.

* A3.2- The player selects resolution of the game as “Lower”.

* A3.3- The player chooses to do not make any change and press ‘ Back’ button and go back.

* A4- The player continues with ‘Start Game’ button.

## Performance Requirement

### Android

•	Android 6 or above.   
•	Preferred resolution of 720×1280 pixels.  
•	Strong internet connection (Wi-Fi, 3G, 4G or 5G).  
### iOS

•	iPhone 6s or above.   
•	iOS 12 or above.  
•	Strong internet connection (Wi-Fi, 3G, 4G or 5G).  

We advise utilizing phones with 2GB or more RAM for the best Beyblade AR Game experience. We advise trying the following troubleshooting actions if your device is frequently crashing or underperforming while you are playing Beyblade AR Game:

•	Make that your device is running the most recent version of the operating system (such as iOS or Android) available.  
•	While playing Beyblade AR Game, close any other open applications.


## Software System Attributes
| Attributes | Description |
| --- | --- |
| Portability |The game can be played on iOS, iPadOS and Android operating systems. |
| Performance |If the system requirements specified in the documentation are met, the player can play the game more comfortably. |
| Usability |Using AR technology, the player must create the ground on which player wants to play.Before the game starts, the player can choose one of the single, multi, or artificial intelligence options from the menu section.The player can choose the room in which player wants to play the game.|
| Adaptability |There is no requirement for adaptability because no data from the run time is collected and saved. |



## Safety Requirement
At least 1 square meter of space is required to play Beyblade1999. This space is required for AR technology to scan. When Beyblade1999 is played for a long time, it can cause sleep disorders, posture disorders, stress and eye problems.




---

# REFERENCES

[1] Software Requirements Specification: "Simulacrum: Simulated Virtual Reality for Emergency Medical Intervention in Battle Field Conditions"




