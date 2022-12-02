# Software Requirement Specification (SRS)

---

| Doğa DÜZGÖL, Ahmet Faruk İLOĞLU, Ayşe ÖZTAN, Egemen CENGİZ, Erce ALTUN|
| --- |
| Department of Computer Engineering, Çankaya University |

# Introduction

Strategy games or strategy games are games in which the casual and often autonomous decision-making skills of the player are of great importance in determining the outcome. Almost all strategy games require an internal decision-tree style of thinking and usually a very high level of situational awareness. Strategy games are also considered descendants of war games and define strategy in terms of the context of war, although this is more partisan. The definition of a strategy game in its cultural context belongs to a tradition that goes back to war games, involves more strategy than the average video game, incorporates the conventions of a particular game, and is represented by a particular community. should be a game.[1] Strategy games use systems powered by artificial intelligence. That's why game manufacturers use artificial intelligence algorithms that can act in the most realistic way in this game genre. Our project will be to play the strategic augmented reality game. In this part of the report, we explained our purpose, the scope of our project, target audience characteristics, glossary, and finally an overview of our SRS document.

## Purpose of This Document

In this project, our aim is to revive and develop the nostalgic Beyblade game with artificial intelligence and multiplayer using augmented reality. This strategic game will bring people of all ages back to the past and offer a competitive game experience. While doing the project, we design it to meet various software requirements such as Artificial Intelligence, Game Engine Physics and Augmented Reality for our game. In single-game mode, the user plays against the AI, and the AI uses damage against the user according to the user's skill usage or at his own will. In multiplayer mode, people launch their Beyblades and fight in real-time. This SRS document contains the project requirements and the Software Requirements Specification for the autonomous vehicle mission.

## Scope of the Project

In our project, it is aimed to develop the strategic Beyblade game played on the arena, which we place on a 3D virtual plane integrated into the real world. Our project can be played both in single and multiplayer. In the single-player game, the difficulty of the game can be adjusted so that the artificial intelligence will fight the user accordingly. The AI ​​will use damage against the user according to the user's skill usage or at his own will. In multiplayer, players will be able to join the same lobby and play against each other. We will combine multiple engineering disciplines to address these applications. Since our game has both single and multiplayer features, we will learn the use of artificial intelligence and networking for game engines. We will use the Unity artificial intelligence library and algorithms when designing the opponent's brain, and we will use the Unity Photon Network tool and algorithms for multi-game lobbies and connections. Our target audience in this project is those who are interested in the world of augmented reality and metaverse and also want to have a strategic gaming experience. Thanks to the user-based design principles, people will enjoy playing the game without any difficulties from the moment they enter the game.

# References 
We used IEEE Std 830™-1998(R2009) Recommended Practice for Software Requirements Specifications.

# Software Requirement Specification (SRS)

---

| Doğa DÜZGÖL, Ahmet Faruk İLOĞLU, Ayşe ÖZTAN, Egemen CENGİZ, Erce ALTUN|
| --- |
| Department of Computer Engineering, Çankaya University |

# Introduction

Strategy games or strategy games are games in which the casual and often autonomous decision-making skills of the player are of great importance in determining the outcome. Almost all strategy games require an internal decision-tree style of thinking and usually a very high level of situational awareness. Strategy games are also considered descendants of war games and define strategy in terms of the context of war, although this is more partisan. The definition of a strategy game in its cultural context belongs to a tradition that goes back to war games, involves more strategy than the average video game, incorporates the conventions of a particular game, and is represented by a particular community. should be a game.[1] Strategy games use systems powered by artificial intelligence. That's why game manufacturers use artificial intelligence algorithms that can act in the most realistic way in this game genre. Our project will be to play the strategic augmented reality game. In this part of the report, we explained our purpose, the scope of our project, target audience characteristics, glossary, and finally an overview of our SRS document.

## Purpose of This Document

In this project, our aim is to revive and develop the nostalgic Beyblade game with artificial intelligence and multiplayer using augmented reality. This strategic game will bring people of all ages back to the past and offer a competitive game experience. While doing the project, we design it to meet various software requirements such as Artificial Intelligence, Game Engine Physics and Augmented Reality for our game. In single-game mode, the user plays against the AI, and the AI uses damage against the user according to the user's skill usage or at his own will. In multiplayer mode, people launch their Beyblades and fight in real-time. This SRS document contains the project requirements and the Software Requirements Specification for the autonomous vehicle mission.

## Scope of the Project

In our project, it is aimed to develop the strategic Beyblade game played on the arena, which we place on a 3D virtual plane integrated into the real world. Our project can be played both in single and multiplayer. In the single-player game, the difficulty of the game can be adjusted so that the artificial intelligence will fight the user accordingly. The AI ​​will use damage against the user according to the user's skill usage or at his own will. In multiplayer, players will be able to join the same lobby and play against each other. We will combine multiple engineering disciplines to address these applications. Since our game has both single and multiplayer features, we will learn the use of artificial intelligence and networking for game engines. We will use the Unity artificial intelligence library and algorithms when designing the opponent's brain, and we will use the Unity Photon Network tool and algorithms for multi-game lobbies and connections. Our target audience in this project is those who are interested in the world of augmented reality and metaverse and also want to have a strategic gaming experience. Thanks to the user-based design principles, people will enjoy playing the game without any difficulties from the moment they enter the game.

# References 
We used IEEE Std 830™-1998(R2009) Recommended Practice for Software Requirements Specifications.

# Overview of Document
The document consists of 3 main titles.
- The first title gives information about the document, such as the articles used as references and the terms used in the article.
- The second title introduces the system. Function properties used, user classes Characteristics and requirements for creating the system.
- The last title gives a detailed introduction to the requirements, such as the interface requirements used and the explanation of the requirements in detail.


# Overall Description
This part will clarify of the principal aspect of Beyblade Augmented Reality system and necessities.

## Product Perspective
Our system includes multiple software subsystems. We also used multiple computer engineering disciplines as we aimed to promote our system as a product. On the other hand, our project includes 4 main computer science concepts: augmented reality algorithms that detect 3D environment, artificial intelligence algorithms, network algorithms and advanced C# game algorithms. We will use the C# programming language for these techniques. Also, there are different tools and IDEs used for the development process. In this section, we have summarized which features are included in the software.
Our Beyblade AR project is divided into two parts: single player mode and multiplayer mode.

Single player mode is a mode in which the player chooses the opponent's strength from the game difficulty selections and fights against artificial intelligence. Both players (user and AI) can use abilities and apply a strategic path.

Multiplayer mode is a mode where people enter a virtual room and play in real time.

## Development Methodology

The project was to be developed using Scrum, an agile software development methodology. Scrum is incremental and iterative. In Scrum, major work is divided into sprints and must be completed within a specific time period (average 30 days). Since Scrum is an agile development methodology, each sprint should have the same iteration length. Each sprint contains tasks with their own story points and risk points. The development team should meet every morning for up to 15 minutes. Scrum has his three main roles: Product Owner, Scrum Master and Development Team. The Product Owner is the person who provides the requirements and the Scrum Master is the person who leads the development team. A development team is a group of developers working on a project as planned. Scrum has several advantages. The first advantage is that short sprints and continuous feedback make it easier to manage change. Another advantage is that the morning meeting allows us to resolve issues quickly. It also allows us to produce quality products within the planned time.

|Sprint 1|Sprint 2|Sprint 3|
|---|---|---|
|1. Getting Beyblade Models| 1. Creating Multiplayer Environment | 1. GUI Design |
|1.1 Arena Model Adjustment|  1.1 Importing Photon Unity Networking Tool for Multiplayer | 1.1 Progress Bar |
|1.2 Beyblade Models' Adjustment| 1.2 Testing of Photon Servers (Without Any Script Changes) | 1.2 Options Panel |
|2. Creating Scenario| 2. Networking Scripting | 1.3 Login Panel / Main Page |
|3. Scripting of Beyblade Movement| 3. UI Design of Matchmaking | 2. Creating Scenes |
|4. Testing of Beyblade Movement| 4. Testing of Multiplayer Environment and Photon Servers (With Script Changes) | 3. Database Design |
||| 3.1 Scripting of database queries |
||| 4. Usability Testing |
||| 5. Release |



## User Characteristic



# References
[1] Dor, Simon (April 2018). ["Strategy in Games or Strategy Games: Dictionary and Encyclopaedic Definitions for Game Studies"](http://gamestudies.org/1801/articles/simon_dor). Game Studies.


# Overview of Document
The document consists of 3 main titles.
- The first title gives information about the document, such as the articles used as references and the terms used in the article.
- The second title introduces the system. Function properties used, user classes Characteristics and requirements for creating the system.
- The last title gives a detailed introduction to the requirements, such as the interface requirements used and the explanation of the requirements in detail.

## Product Perspective
Our system includes multiple software subsystems. We also used multiple computer engineering disciplines as we aimed to promote our system as a product. On the other hand, our project includes 4 main computer science concepts: augmented reality algorithms that detect 3D environment, artificial intelligence algorithms, network algorithms and advanced C# game algorithms. We will use the C# programming language for these techniques. Also, there are different tools and IDEs used for the development process. In this section, we have summarized which features are included in the software.
Our Beyblade AR project is divided into two parts: single player mode and multiplayer mode.

Single player mode is a mode in which the player chooses the opponent's strength from the game difficulty selections and fights against artificial intelligence. Both players (user and AI) can use abilities and apply a strategic path.

Multiplayer mode is a mode where people enter a virtual room and play in real time.

## Development Methodology

The project was to be developed using Scrum, an agile software development methodology. Scrum is incremental and iterative. In Scrum, major work is divided into sprints and must be completed within a specific time period (average 30 days). Since Scrum is an agile development methodology, each sprint should have the same iteration length. Each sprint contains tasks with their own story points and risk points. The development team should meet every morning for up to 15 minutes. Scrum has his three main roles: Product Owner, Scrum Master and Development Team. The Product Owner is the person who provides the requirements and the Scrum Master is the person who leads the development team. A development team is a group of developers working on a project as planned. Scrum has several advantages. The first advantage is that short sprints and continuous feedback make it easier to manage change. Another advantage is that the morning meeting allows us to resolve issues quickly. It also allows us to produce quality products within the planned time.

|Sprint 1|Sprint 2|Sprint 3|
|---|---|---|
|1. Getting Beyblade Models| 1. Creating Multiplayer Environment | 1. GUI Design |
|1.1 Arena Model Adjustment|  1.1 Importing Photon Unity Networking Tool for Multiplayer | 1.1 Progress Bar |
|1.2 Beyblade Models' Adjustment| 1.2 Testing of Photon Servers (Without Any Script Changes) | 1.2 Options Panel |
|2. Creating Scenario| 2. Networking Scripting | 1.3 Login Panel / Main Page |
|3. Scripting of Beyblade Movement| 3. UI Design of Matchmaking | 2. Creating Scenes |
|4. Testing of Beyblade Movement| 4. Testing of Multiplayer Environment and Photon Servers (With Script Changes) | 3. Database Design |
||| 3.1 Scripting of database queries |
||| 4. Usability Testing |
||| 5. Release |



## User Characteristic



# References
[1] Dor, Simon (April 2018). ["Strategy in Games or Strategy Games: Dictionary and Encyclopaedic Definitions for Game Studies"](http://gamestudies.org/1801/articles/simon_dor). Game Studies.
