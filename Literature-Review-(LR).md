# Beyblade AR Game Literature Review

- Doğa DÜZGÖL 
- Ahmet Faruk İLOĞLU 
- Ayşe ÖZTAN 
- Egemen CENGİZ 
- Erce ALTUN

Department of Computer Engineering, Çankaya University

📅 Nov 11, 2022


# Table of Contents
- [Abstract](#Abstract)
- [Introduction](#Introduction)
- [Beyblade Game](#Beyblade-Game)
- [What is a Game Engine?](#What-is-a-Game-Engine)
  - [What Features Should Game Engines Include?](#What-Features-Should-Game-Engines-Include)
- [Photon Unity Networking (PUN)](#Photon-Unity-Networking-(PUN)])
  - [Installing Photon Engine and Connecting to Unity Game Engine](#Installing-Photon-Engine-and-Connecting-to-Unity-Game-Engine)
- [Multiplayer](#Multiplayer)
- [Unity](Unity)
  - [Unity Assets](#Unity-Assets)
  - [Unity Physics](#Unity-Physics)
  - [Unity Scripting](#Unity-Scripting)
    - [Why are we using C# for scripting in our project?](#Why-are-we-using-C-for-scripting-in-our-project)
  - [Unity Animations](#Unity-Animations)
- [What is Augmented Reality (AR)?](#What-is-Augmented-Reality-(AR))
  - [History of AR](#History-of-AR)
  - [Examples of AR](#Examples-of-AR)
  - [What is Virtual Reality (VR)?](#What-is-Virtual-Reality-(VR))
  - [Virtual Reality (VR) vs Augmented Reality (AR)?](#Virtual-Reality-(VR)-vs-Augmented-Reality-(AR))
  - [Advantages and Disadvantages of AR](#Advantages-and-Disadvantages-of-AR)
    - [Advantages of AR](#Advantages-of-AR)
    - [Disadvantages of AR](#Disadvantages-of-AR)
  - [ARKit](#ARKit)
  - [ARCore](#ARCore)
  - [ARKit vs ARCore](#ARKit-vs-ARCore)
  - [ARToolKit](#ARToolKit)
    - [The History of ARToolKit](#The-History-of-ARToolKit)
    - [How ARToolKit Works](#How-ARToolKit-Works)
    - [Advantages of ARToolKit](#Advantages-of-ARToolKit)
  - [How Pattern Can Be Track?](#How-Pattern-Can-Be-Track?)
  - [How Trackable Image Pattern Process?](#How-Trackable-Image-Pattern-Process)
 - [What is Artificial Intelligence (AI)?](#What-is-Artificial-Intelligence-(AI))
    - [Applications of AI](#Applications-of-AI)
    - [AI in Gaming](#AI-in-Gaming)
        - [Techniques and Terms for AI In Games](#Techniques-and-Terms-for-AI-in-Games)
    - [AR & AI & Games Relation](#AR-AI-and-Games-Relation)
- [Conclusion](#Conclusion)
- [References](#References)

## Abstract
*[EN]* - Today, everyone knows that video games are one of the most loved entertainment industries in the world. As the game development field has grown, the expectations of gamers from the story and gameplay in the games have increased. In addition, since children are introduced to technology at an early age, the mobile game industry has developed itself tremendously. In the 80s and before, children used to go out to the streets and play with their stone toys. Over time, the toys derived from these tools gave way to Beyblade-type toys in the 2000s. Finally, all new-time children are officially in the game culture by playing digital games. In the past, children could not play alone when they did not have friends, now it is not even possible for children to be bored thanks to artificial intelligence. Artificial intelligence has been integrated into competitors and similar actors in the game in order to increase the enjoyment of the users in solo games, making the game more enjoyable. Thus, the players began to feel as if they were playing the game they were playing, not against artificial intelligence, but against a real player. Afterwards, in the near decade, augmented reality came into our lives and enabled technology to get out of abstraction and take a 3D concrete view. AR is now used in every part of our lives in the field of play, health, education, and entertainment. In this article, we explore the vast computer science literature to evaluate how artificial intelligence and augmented reality work in a vintage Beyblade game. By quoting from articles that address the topic, we will examine it in depth.

*[TR]* - Bugün herkes video oyunlarının dünyanın en sevilen eğlence endüstrilerinden biri olduğunu biliyor. Oyun geliştirme alanı büyüdükçe oyun severlerin oyunlarda hikayeden ve oynanıştan beklentileri arttı. Ayrıca çocukların teknoloji ile erken yaşta tanışması ile birlikte mobil oyun sektörü de kendini müthiş bir şekilde geliştirdi. 80'ler ve öncesinde çocuklar sokaklara çıkar taş oyuncaklarıyla oynarlardı. Zamanla bu aletlerden türetilen oyuncaklar 2000'li yıllarda yerini beyblade tipi oyuncaklara bıraktı. Son olarak tüm yeni zaman çocukları resmen dijital oyunlar oynayarak oyun kültürünün içindedir. Eskiden arkadaşları yokken çocuklar tek başlarına oynayamıyorlardı, şimdi yapay zeka sayesinde çocukların sıkılması bile mümkün değil. Kullanıcıların solo oyunlarda daha fazla keyif almaları için oyundaki rakip ve benzeri aktörlere yapay zeka entegre edilerek oyunu daha keyifli hale getirildi. Böylece oyuncular oynadıkları oyunu yapay zekaya karşı değil de gerçek bir oyuncuya karşı oynuyormuş gibi hissetmeye başladılar. Daha sonra, yaklaşık on yıl içinde hayatımıza artırılmış gerçeklik girdi ve teknolojinin soyutlamadan çıkıp 3 boyutlu somut bir görünüm almasını sağladı. AR artık hayatımızın her alanında oyun, sağlık, eğitim ve eğlence alanında kullanılmaktadır. Bu makalede, eski bir Beyblade oyununda yapay zeka ve artırılmış gerçekliğin nasıl çalıştığını değerlendirmek için geniş bilgisayar bilimi literatürünü araştırıyoruz. Konuyu ele alan makalelerden alıntı yaparak derinlemesine inceleyeceğiz.

## Introduction
A childhood love of gaming has developed into an addiction for teenagers, adults, and even the elderly. In today's simple games, "players engage in artificial conflict that is defined by the rules and results in a measurable outcome," as the phrase goes. Players frequently need to complete specific objectives in artificial skirmishes used in video games in order to earn points. For instance, gathering items, improving one's health or abilities through interaction, critically striking an adversary, etc. By playing these games, the younger generation has developed skills like being able to easily access information at a young age and effectively use that information. They frequently have no trouble solving problems in their daily lives as a result of these abilities. [33]

Artificial intelligence has been incorporated into games, which has resulted in the addition of new features, modifications to the environments, and the use of a fluid progression method. Dynamic developments started to be presented to the players as the game went on. The developers made these adjustments to the game in order to increase player enjoyment, and these adjustments provided the players with new experiences.

With the addition of augmented reality to games, games have become more realistic, educational, and enjoyable. We witnessed the addition of augmented reality to games most clearly in 2016 when Pokémon GO came out and created a big wave.

Beyblade 1999 is a nostalgic strategy game where you fight as if you are fighting in the real world with augmented reality (AR), you fight with different types of artificial intelligence-integrated enemies and you can play with your friends, advance strategically, and give fun moments. The main goal of the player is to have their Beyblade stay in the game longer than their opponent (AI) or disqualify their opponent from the game by using their Beyblade abilities.

## Beyblade Game
Beyblade is a spinning top toy line released in Japan in July 1999. Both the toys and their names were inspired by Beigoma, a traditional spinning top. The toy series was introduced in 1999 with a manga series of the same name, and it has become one of the greatest joys of a generation. We will bring this nostalgic toy, which has become the indispensable toy of the children of the 2000s, to life in its most technological way. [1]

![image](https://user-images.githubusercontent.com/57298922/201356728-44261f1e-69c8-499a-bca5-659f21025cc6.png)

## What is a Game Engine?
For the creation of games and multimedia material, game engines are sophisticated and multifaceted tools. Game engines should support a wide range of game development tasks, rendering, physics, audio, animation, artificial intelligence, and UI design. A game engine's primary objective is to abstract typical video game characteristics, enabling the reuse of code and game assets across many titles. [2]

### What Features Should Game Engines Include?
A game engine should have the following functions:

A rendering engine, for 2D or 3D graphics, Input handling (for keyboard & mouse, touch devices or other hardware, etc.), Game loop (the internal routine than recalculates game events every frame), A physics engine, with collision detection and response, sound, A scene graph (which manages graphical elements and their relationships on the screen), Animation (for 2D sprites or 3D models), Memory management. Scripting, artificial intelligence, networking, streaming, localization support, and multi-platform publication are examples of additional features. [3]

Some Popular Game Engines:
- Unreal Engine 
- Unity 
- Amazon Lumberyard
- CryEngine 
- GameMaker: Studio
- Godot
- Cocos2d [4]

## Photon Unity Networking (PUN)
Photon Unity Networking is the abbreviation for PUN. It enables gamers and game developers to quickly integrate Photon with the Unity framework. By doing this, you can create the foundations for a network that works and for servers that operate quickly. PUN is an excellent and quick way to transfer servers, rooms, and other features that make games operate smoothly in addition to real-time.  

PUN connects to a dedicated server that provides player rooms, matchmaking, and in-room communication at all times. Multiple servers are used by Photon Unity Networking in the background: While several "Game Servers" control the actual rooms, a "Master Server" keeps track of all the rooms and match players (matches).

### Installing Photon Engine and Connecting to Unity Game Engine
The first step is to sign up and sign in to a free Photon Unity (PUN) account. The PUN Wizard opens when you import the PUN into a new project. Alternatively, you can open it from the Window > Photon Unity Networking menu.

![image](https://user-images.githubusercontent.com/57298922/201359019-d50a734a-0005-40ce-9f72-a1f07dbd41c3.png)

Next, we connect to the client by writing the code "PhotonNetwork.ConnectUsingSettings()". Then we make the server settings. [7]

Server settings are where user rooms configure the way matches and players connect. Users have the option to connect to regional servers, AppId, and game version from this window.

![image](https://user-images.githubusercontent.com/57298922/201359335-4c5097ae-73d0-40a1-af1c-87018eba1e71.png)

## Multiplayer
There are certain methods used to develop multiplayer games. Thanks to the "Netcode" released by Unity in recent months, it is no longer necessary to spend a lot of time on low-level protocols and network frameworks. But at the moment Netcode is a network library that is not meant to be used for massive multiplayer game designs. It is mostly suitable for 2-8 player game designs. In addition, this library contains debugging tools to fix bugs faster.

All of your project's netcode-related settings are contained in the NetworkManager, which is a necessary Netcode for GameObjects (Netcode) component. NetworkManager has very useful features. Below are some of them.

**Protocol Version:**  Set this value to help distinguish between builds when the most current build has new assets that could cause issues with older builds connecting.

**Tick Rate:**  This value controls the network tick update rate.

**Connection Approval:** This enables connection approval when this is checked and the NetworkManager.ConnectionApprovalCallback is assigned.

**LogLevel:**  Sets the network logging level

**PlayerPrefab:**  When a prefab is assigned, the prefab will be instantiated as the player object and assigned to the newly connected and authorized client. [7]

This and all other NetworkManager features work together with Netcode. In order to download Netcode and add it to our project, it is necessary to download Unity versions that support Netcode. These are Unity 2020.3, 2021.1, 2021.2, and 2021.3 LTS. In addition, Netcode supports Windows, MacOS and Linux, iOS, and Android platforms. But Netcode does not support the WebGL platform because it does not allow access to IP Sockets. [8]

## Unity
Unity is a cross-platform game engine and integrated development environment (IDE) for creating interactive media, usually video games and simulations, by Unity Technologies. Unity was first announced and released as a game engine for Mac OS X at Apple Inc.'s Worldwide Developers Conference in June 2005. The engine has since been gradually expanded to support a variety of desktop, mobile, console, and virtual reality platforms. As CEO David Helgason puts it, Unity is "a toolset for building games and the technology that runs the graphics, sound, physics, interactions, and networks." [9]

### Unity Assets
An asset is any item in a Unity project that is used to build a game or application. Assets can represent visual or audio elements in the project, such as 3D models, textures, motion graphics, sound effects, or music. Assets can also represent more abstract elements such as color gradients, animation masks, or arbitrary text or numeric data for any use.

An asset can come from a file created outside of Unity, such as a 3D Model, audio file, or image. Some asset types can also be created in Unity Editor. Through the Unity Asset Store, creators can create user-generated assets and market them to other video game developers. [10]

### Unity Physics
Unity physics can be simulated to ensure that objects in a Unity project accelerate and respond appropriately to collisions, gravity, and other forces. In Unity, one can choose from a variety of physics engine implementations, including 3D, 2D, object-oriented, and data-oriented options, depending on the needs of the project. [11]

### Unity Scripting

Unity provides three programming languages to its developers: Boo, C#, and Unity JavaScript (commonly referred to as UnityScript). The developers should be able to implement the same content regardless of their preferred language using any one of these scripting languages. [9]

## Why are we using C# for scripting in our project?
C# is the more popular programming language than the other 2 languages used to create games in the Unity game engine. The C# scripts that power Unity and control every function of the engine are stored in code files. Scripts are still the best way to add unique interactions and actions to a game environment, despite the fact that many new tools now exist that enable developers to create games without them. Since C# can be implemented more easily and more effectively with an object-oriented program, we decided to script our game with C#. [12]

### Unity Animations
Animation features in Unity include retargetable animations, complete runtime control over animation weights, event calling from within the animation playback, complex state machine hierarchies and transitions, blend shapes for facial animations, and many more. In addition, the Animator widget in Unity contains elements that we choose the order of the animations and how, where, and when they play. [13]

![image](https://user-images.githubusercontent.com/57298922/201360253-a9c829bd-8c7e-4ead-9d7e-c301049d6b9a.png)

## What is Augmented Reality (AR)?
Augmented reality (AR) is an enhanced version of the real physical world that is achieved through the use of digital visual elements, sound, or other sensory stimuli and delivered via technology.

One of the main objectives of augmented reality is to draw attention to specific physical world characteristics, understand these characteristics better, and derive clever and approachable insights that may be used in practical contexts. [14]

Augmented reality has started to be used in many fields such as education, security, defense, medicine, game development, and decoration.

### History of AR
- 1968: Ivan Sutherland invents the head-mounted display and positions it as a window into a virtual world.
- 1975: Myron Krueger creates Videoplace to allow users to interact with virtual objects.
- 1980: Steve Mann creates the first wearable computer, a computer vision system with text and graphical overlays on a photographically mediated scene.
- 1987: Douglas George and Robert Morris create a working prototype of an astronomical telescope-based "heads-up display" system (a precursor concept to augmented reality) which superimposed in the telescope eyepiece, over the actual sky images, multi-intensity star, and celestial body images, and other relevant information.
- 1990: The term augmented reality is attributed to Thomas P. Caudell, a former Boeing researcher.
- 1992: Louis Rosenberg developed one of the first functioning AR systems, called Virtual Fixtures, at the United States Air Force Research Laboratory—Armstrong, that demonstrated benefit to human perception
- 1999: Frank Delgado, Mike Abernathy et al. report successful flight test of LandForm software video map overlay from a helicopter at Army Yuma Proving Ground overlaying video with runways, taxiways, roads, and road names.
- 2000: ARToolKit, an open-source SDK, was developed by a Japanese scientist Hirokazu Kato.
- 2004: Outdoor helmet-mounted AR system demonstrated by Trimble Navigation and the Human Interface Technology Laboratory (HIT lab)
- 2008: Wikitude AR Travel Guide launches on 20 Oct 2008 with the G1 Android phone.
- 2009: ARToolkit was ported to Adobe Flash (FLARToolkit) by Saqoosha, bringing augmented reality to the web browser.
- 2015: Microsoft announces Windows Holographic and the HoloLens augmented reality headset. The headset utilizes various sensors and a processing unit to blend high-definition "holograms" with the real world.
- 2016: Niantic released Pokémon Go for iOS and Android in July 2016. The game quickly became one of the most popular smartphone applications and in turn spikes the popularity of augmented reality games.
- 2019: Microsoft announces HoloLens 2 with significant improvements in terms of field of view and ergonomics.[34]

### Examples of AR

**Pokémon Go:** The most well-known augmented reality gaming app is Pokémon Go. This program is renowned for its outstanding usability and performance. The game itself is very captivating, and upon its July 2016 release, it swept the globe by storm. There are several mobile AR applications that will undoubtedly take inspiration from this app. The gaming industry's turning point was when it first appeared. The game provides a virtual battlefield and realistically brings virtual items to life. The users are able to view and catch Pokémon nearby.

![image](https://user-images.githubusercontent.com/57298922/201381607-dc23698e-d057-4567-8d2f-2e44d6e010fc.png)

**Harry Potter: Wizards Unite:** The possibilities of reality are enhanced by an exceptional spiritual journey. A disaster has befallen Harry Potter's magical realm in the adventure and narrative game Harry Potter: Wizards Unite. 
To resolve this problem and defeat the adversaries, the Wizards of the world must band together. The wizard who plays the game must battle his way through adversaries and gather various components. This game is specifically made for fans of fantasy and adventure. For the fans, the augmented reality app incorporates several cameos of well-known figures.

![image](https://user-images.githubusercontent.com/57298922/201382021-ce51896d-a5c3-4f9f-b451-4249d41d3730.png)

**Knightfall AR:** A game that immerses the player in the realm of knights and warriors for battle strategy. The goal is to keep Acre safe from the adversaries (Mamluk Warriors). The video games throw the player onto a smooth surface. You can shoot at the enemy troops as they advance toward you using the user's viewpoint as a targeting system. In AR mode, you can defeat adversaries, acquire riches, bolster your fortifications, and drive back troops. You unlock features and take on new challenges as you progress and win battles. AR works its magic throughout games to give the user a real-time, exciting experience.

![image](https://user-images.githubusercontent.com/57298922/201382105-fd604400-e4e8-434a-ba85-fa958b673fcd.png)

**Zombie, Run!:** A free software that caters to individuals who enjoy a morning jog around the city and delivers exciting adventures to Android and iOS users. You won't be able to go for a morning run the same way after you start using this augmented reality game app. The player is immediately thrust into a world full of zombies where they must flee and gather objects along the way in order to survive the zombie invasion. The game also includes music and inspirational narration to help you get motivated to exercise in the morning.

![image](https://user-images.githubusercontent.com/57298922/201382202-03cbe466-3849-4f63-8f14-6b6ca908fce4.png)

**Jurassic World Alive:** Explore the primordial era when enormous creators walked the Earth. The Jurassic World will transport you to a setting where untamed dinosaurs roam freely among contemporary societies. You can investigate various facets of the Jurassic era, encounter mammoths, dinosaurs, tyrannosaurus, and Pteranodons, and gather DNA samples to produce your own raptor. Additionally, you can compete against other creatures in real time and share your creation with other people. The quick mechanism of the game and experience is designed to thrill the player. This exceptional augmented reality adventure app made it to this list of motivating apps thanks to its well-designed graphics. [22]

![image](https://user-images.githubusercontent.com/57298922/201382290-e3123af9-13e7-4d56-863f-312130bbdccd.png)

### What is Virtual Reality (VR)?
Virtual reality (VR) is an artificial digital environment that completely replaces the real environment or "real world". Participants can navigate the virtual world. Thanks to VR technology, the user is in the virtual environment, the user can see, access, capture, and reshape this environment not only from a single angle but also from many different angles. Today, VR technology is used in many areas such as entertainment, automotive, education, health, tourism, and military. [15][16]

### Virtual Reality (VR) vs Augmented Reality (AR)?
Augmented reality combines the existing real-world environment with a virtual world. Smartphones or tablets can be used for AR. The user directs the camera of this device to a point. Virtual reality puts the users in a completely virtual environment. Eye-covering headsets and headphones are used for VR. AR immerses the user partially in the action, while VR completely immerses the user in the action.

### Advantages and Disadvantages of AR 

#### Advantages of AR
- A better experience is provided to users by augmented reality. As an illustration of this experience, when users hold their phones up to a building, you can view the building from various angles and utilize advanced maps to figure out where you are in relation to the building.
- To use augmented reality, smartphone users simply need to point their camera at an object. [17]

#### Disadvantages of AR
- The creation and upkeep of AR technology-based initiatives are expensive. In addition, making AR-based gadgets is expensive.
- Applications based on augmented reality raise privacy concerns. [17]

### ARKit
Apple's augmented reality software for iOS mobile devices is called ARKit.Developers can create AR experiences for iOS and iPadOS as a result. The AR object "appears" in the physical surroundings by overlaying virtual pictures to real-world things. With the 2020 update, Apple introduced the built-in LiDAR technology, which gives customers new experiences and improves the environment. LiDAR is used to calculate the distance between the device and the surface, the time it takes for a light pulse to travel from a device to the surface and back. A single dot is formed as a result of each light pulse. A topographic map of the user's surroundings is made using "point clouds," which are collections of these points. [18][19]

### ARCore
Google's framework for creating augmented reality experiences is called ARCore.Your phone can perceive its surroundings, comprehend the outside world, and interact with information thanks to ARCore, which makes use of many APIs.To enable shared AR experiences, some APIs are accessible on iOS and Android. To combine virtual material with the real world as seen through your phone's camera, ARCore makes use of three crucial capabilities:
- The phone can comprehend and track its position in relation to the outside world thanks to motion tracking.
- Through environmental knowledge, the phone can determine the size and placement of any kind of surface, including inclined, horizontal, and vertical surfaces like walls, coffee tables, and the ground.
- The phone can assess the amount of light present in the surrounding area.

When you move your phone, ARCore generates a universe in which it can place virtual things after memorizing the surroundings. It recognizes specific characteristics that enable it to track how these dots move in response to the movements of your camera using motion-tracking technology. When you set an object, it determines its position in relation to other objects, and when you come back to the same location, the object is reproduced. [18][19][20][21]

### ARKit vs ARCore
- If you're looking to build AR apps that track user movements to manipulate on-screen images, ARKit will often be the more efficient option.
- ARKit offers faster, more accurate, and more powerful tools.
- Developers using ARCore can develop for Android as well as Apple devices. This is an advantage that ARKit developers don't have.
- ARKit is better for image recognition and certain iOS tasks, while ARCore is better for general graphics processing and gaming. [18][19][20][21]

### ARToolKit
Augmented reality might not be as complex and exciting as a virtual reality simulation ride, it could end up being a highly practical tool in our daily lives. It provides the potential to enhance and glamorize the things we see, hear, and feel by bringing components of the virtual world into the real world. When ARToolKit originally appeared, it was a game changer for the majority of augmented reality (AR) developers because it was free and open source in addition to being an excellent tool for AR. [23]

#### The History of ARToolKit
When Hirokazo Kato joined the HITLab in 1999, ARToolKit was created. The shared space project received its initial demonstration at SIGGRAPH 1999. Support for Windows DirectShow Video has undoubtedly contributed to the widespread adoption of many exhibitions. 
Significant changes have been made in recent years (multiplatform, better tracking algorithm).

- 1999 First public demonstration @ SIGGRAPH
- 2001 v1, with square tracking, released open source
- 2001 ARToolworks Incorporated, begins selling the Pro version
- 2004 NFT tracking integrated into ARToolKit
- 2004 v2 released open source
- 2008-10 iPhone 3g Support, Open-Source Innovation
- 2011-14 Android support added, further extending platform support
- 2015 Acquired by DAQRI, pro version open sourced
- 2017 ARToolKit-6 The big release in the AR industry. [23]

#### How ARToolKit Works
Although there are numerous stages required, most of them are rather simple in concept. Computer-generated images are often inserted into real-life images. An image is first captured by a camera and sent into the route to start the process. The image is then examined for distinctive, specific markers. If the pattern is detected, the computer will keep track of it or sort it out by comparing it to a number of other patterns in a pre-built database. If a match is discovered, the algorithm understands which object (3D Model) to connect to that particular pattern. When that solely distinct pattern is discovered, the 3D object that was saved in the database will be rendered or displayed.

![image](https://user-images.githubusercontent.com/57298922/201384959-bd1afd8f-cd00-4b19-9631-9d86428a80a9.png)

For additional information of ARToolKit; the following are supported by the most recent version of ARToolKit, version 6. 

For computer:
- MacOS
- Windows
- Linux
		
For mobile phones:
- iOS
- Android
- SymbianOS

Additionally, a Unity game engine plugin for ARToolKit is accessible. The plugin is compatible with OS X, Windows, Android, and iOS versions of Unity. [23]

#### Advantages of ARToolKit
- Caters Almost all available platform now
- Easy to implement 
- Easy to use
- Have a wide range support
- Fully detailed documentation
- Free and open source [23]

### How Pattern Can Be Track?
Planar textured surfaces are among the natural properties of images and documents that ARToolKit NFT can identify and monitor. However, in order to do this, ARToolKit NFT has to know in advance how the surface would look. As a result, in order for the system to recognize and track the surface, it must first be trained with a surface. A set of data that may be used for real-time tracking in applications employing the ARToolKit SDK is the training's output.

The surfaces that can be used with ARToolKit NFT are subject to the enumerated limitations. 

- Rectangular images of the surfaces that need to be tracked must be provided. 
- Jpeg format must be used for the photos. 
- The surface needs to have a decent quantity of tiny detail, sharp edges, and texture (a low degree of self-similarity and high spatial frequency). Large swaths of one flat color in images, as well as images that are blurry or have soft details, will not track effectively, if at all. It is challenging to identify separate feature points in such photos. 
- When the camera is closer to the image or when a higher resolution image is used, the ability to extract feature points at higher levels of detail will be enabled by larger or higher resolution images (more pixels).

To implement NFT tracking, the ARToolKit NFT tracker does not necessitate enhancing the image using Natural Feature Tracking with Fiducial Markers. However, when utilizing the NFT tracker, fiducial markers can also be included in the dataset together with NFT markers for more effectiveness and robustness. [23]

![image](https://user-images.githubusercontent.com/57298922/201385730-c7fde050-91d0-4472-bc2d-34086cc0df86.png)

Figure 1: You could see a printed pinball picture system where other shape can be defined

![image](https://user-images.githubusercontent.com/57298922/201386032-26777f71-974c-4dad-b949-f6b35f6e0294.png)

Figure 2: The pattern gets its own coordinate 

### How Trackable Image Pattern Process?
Every trackable visual pattern has its own coordinate system and understands when to display 3D models.

Define a new coordinate system with the origin at the middle of the pattern; that would be acceptable. As seen in figure 3, the z-axis may be outside the pattern's plane while the x and y-axes may be on it.

![image](https://user-images.githubusercontent.com/57298922/201386173-b84c6482-1054-428a-9020-7fd270f9de66.png)

Figure 3: Having the x and y axis and point of origin

Therefore, as illustrated in figure 4, when a 3D Model (Item) is placed on top of the pattern, it will remember and obtain the coordinates of the object.

![image](https://user-images.githubusercontent.com/57298922/201386217-7c2ded9c-87e3-4726-a5b6-6ccc28b0a5e7.png)

Figure 4: A Model is place on the pattern.

When the box is ultimately superimposed over the camera image, it appears as though it is actually standing on the pattern in real life, as seen in figure 5. The placement of the pattern in the camera image, as seen from the camera. [23]

![image](https://user-images.githubusercontent.com/57298922/201386291-318e2d35-469e-4be6-b3dc-19145877338b.png)

Figure 5: The camera has its own coordinate system where the pattern will be defined

## What is Artificial Intelligence (AI)?
Artificial intelligence (AI) is the emulation of human intellect in devices that have been designed to behave and think like humans. The phrase may also be used to refer to any computer that demonstrates characteristics of the human intellect, such learning and problem-solving. Ability to reason and take actions that have the highest likelihood of reaching a certain objective is the ideal quality of artificial intelligence. Machine learning (ML), a subtype of artificial intelligence, is the idea that computer systems can automatically learn from and adapt to new data without human assistance. Deep learning algorithms allow for this autonomous learning by ingesting vast quantities of unstructured data, including text, photos, and video. Artificial intelligence is founded on the idea that human intellect can be described in a way that makes it simple for a computer to imitate it and carry out tasks of any complexity. [24]

### Applications of AI
Artificial intelligence can be very helpful in a variety of fields, including astronomy to solve complex universe problems, health care to speed up diagnosis, finance for automation, chatbot, adaptive intelligence, and algorithm trading, social media for identify tags and user requirements, education, e-commerce, travel, and a countless number of other fields. Additionally, there is a significant influence on our topic, gaming. [25]

### AI in Gaming
Video game responsiveness and adaptability are referred to as artificial intelligence. These AI-powered dynamic experiences are often created by NPCs, or non-player characters, that behave intelligently or imaginatively as though they were being directed by a human gamer. An NPC's behavior in the game environment is determined by AI. [26] It has several applications in the gaming business. For instance:

**1. Adaptive games need reinforcement learning:** A kind of machine learning called reinforcement learning enables the machine to adapt its behavior based on input from the outside world. Games provide a lot of promise for advanced learning.

**2. Maintain high-quality player interaction:** AI grows clever enough to react genuinely to live input rather than predetermined narratives, resulting in increased realism and natural interactions between players and environments. AI can also assist some fascinating marketing applications, but only provided a good user experience is maintained. [27]

**3. Improving the Overall Gaming Experience:** Modern gamers pay close attention to how colorful and dynamic the game is in every manner. AI has the capacity to play a significant role in elevating the game experience through ongoing scenario optimization.[28]

#### Techniques and Terms for AI in Games
Most games employ extremely basic AI strategies, some of which, from an academic perspective, wouldn't even be called AI in the first place. Because of how easy they are to use and how powerful they are structurally, finite state machines (FSMs) are the time favourite of game AI and are employed in every computer game. Due to their inherent simplicity, decision trees may also be seen in a lot of video games. These trees, however, are frequently concealed by implementations made up of nested if/else clauses. The constrained and hurried game production timelines are mostly to blame for the employment of such tactics [29]. Here are some in-depth explanations of game AI terminology and techniques: 

**1. NPC Control:**
**a. Agents:** An agent is a type of object that has the ability to gather information about its surroundings and base decisions on it in order to accomplish a goal. An agent in a video game frequently depicts a non-player character (NPC), but it can also stand in for a more complex system, such a rival in a strategy game.

**b. States:** An agent's location's environment can be described as being in a particular state. When an agent (or the player) takes an action, the state may change. The set of potential states for an agent is referred to as its state space. This is a crucial principle because the main goal of the majority of AI techniques is to browse or explore the state space in order to choose the optimal course of action given the current circumstances. Thus, the type of AI techniques that can be applied is influenced by the state space's properties.

**c. Pathfinding:** It is vital to specify the NPC's range of motion within the game world as well as how it can interact with its surroundings. Finding the shortest route between two points, or pathfinding, is thus frequently one of the fundamental components of sophisticated AI systems. The A* algorithm is the most used pathfinding algorithm. It is a quicker variant of the Dijkstra algorithm, which is an earlier algorithm. The basic idea behind Dijkstra's method is very straightforward: he will proceed through each grid cell in the order determined by how far it is from the starting cell until he finds the target cell.

![image](https://user-images.githubusercontent.com/57298922/201387543-4875a136-2cac-4a5a-87d2-56b53af8a258.png)

A* may only find an approximation of the solution, but Dijkstra always gets the best solution. However, he will complete the task far more quickly, which is important in a computer game. The method estimates roughly the general direction that he has to travel to get closer to the destination in addition to knowing the distance between each square and the starting square. Then, it will attempt to traverse the graph, always moving in the direction of the objective, which enables much quicker discovery of a solution. The Jump Point Search (JPS) approach was developed as an alternative to the A* algorithm. In contrast to A*, which can only search for its path square by square, it permits searching under specific conditions to skip multiple squares at once and save time. Today's pathfinding systems in video games are frequently modifications of A* or JPS that have been tailored to the unique challenges of each game. [30]

**2. Ad Hoc Behavior Authoring:**
Ad Hoc methods are expert systems, where a set of principles that will be used to describe the AI behaviour must be manually defined. Therefore, the methods for navigating the state space are manual. Ad-hoc approaches, in contrast to search algorithms like A*, may not really be classified as traditional AI, but the industry of video games has long regarded them as such.

**a. Finite state machine:** A finite automata enables the manual definition of an agent's goals and stimuli in order to control its behavior. One or more states are described for each objective, and for each state, the NPC must take one or more actions. The set of an agent's states along with all of the transitions between them can therefore be represented by a finite automaton. The agent will always behave accordingly if the states and transitions are clearly stated. Since you only need to manually write the rules that define the many states and transitions, finite automata's key benefit is that they make it easy and rapid to simulate a relevant behavior. They are also useful since they provide you a visual representation of how an NPC could act. A finite automaton, on the other hand, lacks flexibility since, once it has been developed and put into use, the AI's behavior cannot change or evolve. The NPC will consistently do the same activities to get the same goal. Typically, a flow diagram is used to illustrate finite automaton. [30]

![image](https://user-images.githubusercontent.com/57298922/201387742-65736de8-a8d1-4c10-bc24-e3e418db54ed.png)

**b. Behavior trees:** Finite automaton and behavior trees are extremely similar, however behavior trees are based solely on actions (rather than states) and express the many transitions between actions as a tree. The representational structure of a trees make it considerably easier to implement complicated activities. Additionally, it is easier to maintain since browsing the tree rather than using a flow chart gives one a clearer notion of the agent's potential courses of action. [30]

![image](https://user-images.githubusercontent.com/57298922/201387804-2acac5b3-f800-4e73-ae5d-bbcf984109d6.png)

### AR, AI, and Games Relation
AI algorithms may be used by AR developers to deliver features like improved interaction with the actual environment.

Artificial intelligence (AI) techniques like machine learning and deep learning are ideal for AR settings because:
- Since cameras are continuously on, there is chance to gather additional data for the AI algorithm to learn from. 
- Due to the fact that AR settings rely on several sensors, including GPS, the input to the AI system is extensive. Compared to systems that rely solely on a single sensor, this offers more reliability.[31]

Based on the information above, we can conclude that artificial intelligence is also very helpful for augmented reality games because these games use virtual assets that are superimposed over the real world, necessitating the use of artificial intelligence to detect and react to changes in the real world. One cannot presume a constant world that is only susceptible to the player's in-game choices. The aforementioned justifications for artificial intelligence in games and its applications also apply to augmented reality games. [32]

## Conclusion
In summary, in an environment where the game industry is growing, it is inevitable that AR games will also be popular. AR-style games add more realism to games and draw users more in. For example, thanks to Pokemon GO, people have found the experience of reliving their childhood feelings thanks to AR game. Based on this idea, we redesigned the Beyblade game with AR technology and aimed to make it a game closer to a more realistic player experience with AI. In light of all this, our research focuses on AR Beyblade with AI to achieve the team purpose or desired results.

## References
[1]https://en.wikipedia.org/wiki/Beyblade

[2]https://core.ac.uk/download/pdf/84832291.pdf
   
[3]https://pdfs.semanticscholar.org/b656/0c35ce1f0484cc2fc75cada34b580953c9ff.pdf
 
[4]https://www.incredibuild.com/blog/top-7-gaming-engines-you-should-consider

[5]https://documentation.help/Photon-Unity-Networking-1.91/general.html
 
[6]https://www.researchgate.net/profile/Pratik-Patil-11/publication/312591645_Cross-platform_Application_Development_using_Unity_Game_Engine/links/5884d39faca272b7b44a847f/Cross-platform-Application-Development-using-Unity-Game-Engine.pdf
 
[7]https://www.theseus.fi/bitstream/handle/10024/108970/Jetsonen_Timo.pdf?sequence=1
  
[8]https://docs-multiplayer.unity3d.com/
   
[9] John K. Haas, A History of the Unity Game Engine, March 2014
  
[10]https://docs.unity3d.com/Manual/AssetWorkflow.html
 
[11]https://docs.unity3d.com/Manual/PhysicsSection.html
 
[12]https://hub.packtpub.com/harrison-ferrone-why-c-preferred-programming-language-building-games-unity/
 
[13]https://docs.unity3d.com/Manual/AnimationSection.html
 
[14]https://www.investopedia.com/terms/a/augmented-reality.asp
 
[15]https://ieeexplore.ieee.org/abstract/document/666641
 
[16]https://techinnovations.info/why-every-organization-needs-an-augmented-reality-strategy/?gclid=EAIaIQobChMIutnf4MSc-wIViJeyCh0p1gljEAAYASAAEgLcqfD_BwE
 
[17]https://www.myayan.com/advantages-and-disadvantages-of-ar-augmented-reality

[18]https://www.modelry.ai/blog/arkit-vs-arcore#:~:text=Both%20kits%20have%20their%20strengths,alongside%20the%20hardware%20they%20serve

[19]https://www.makeuseof.com/is-arcore-or-arkit-better-for-augmented-reality/

[20]https://developers.google.com/ar/develop

[21]https://medium.com/mindorks/what-is-arcore-by-all-you-need-to-know-to-get-started-b3715734cdd3

[22] https://www.tekrevol.com/blogs/22-best-augmented-reality-games/

[23] http://devfun-lab.com/1240

[24] [https://www.investopedia.com/terms/a/artificial-intelligen ce-ai.asp](https://www.investopedia.com/terms/a/artificial-intelligen%20ce-ai.asp)
 
[25] https://www.javatpoint.com/application-of-ai 

[26]https://www.arm.com/glossary/ai-in-gaming#:~:text=AI%20in%20gaming%20refers%20to,behavior%20in%20the%20game%20world.
 
[27]https://bernardmarr.com/the-amazing-ways-ai-and-machine-learning-are-used-in-the-gaming-industry/
 
[28] https://pianalytix.com/role-of-artificial-intelligence-in-gaming/

[29] https://www.michelepirovano.com/pdf/fuzzy_ai_in_games.pdf

[30] https://www.saagie.com/blog/artificial-intelligence-in-video-games/ 

[31]https://research.aimultiple.com/ar-ai/#:~:text=AR%20software%20derives%20information%20about,text%20analysis%2C%20and%20scene%20labeling

[32]https://mark-riedl.medium.com/augmented-reality-games-need-artificial-intelligence-b8f57ec4e5a9#:~:text=Because%20the%20game%20plays%20out,game%20actions%20of%20the%20player. 

[33] K. Salen and E. Zimmerman, Rules of Play: Game Design Fundamentals, vol. 1, MIT Press, 2004.

[34] https://en.wikipedia.org/wiki/Augmented_reality
