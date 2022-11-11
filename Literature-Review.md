# Beyblade AR Game Literature Review

Doğa DÜZGÖL, Ahmet Faruk İLOĞLU, Ayşe ÖZTAN, Egemen CENGİZ, Erce ALTUN

Department of Computer Engineering, Çankaya University

Nov 11, 2022


# Table of Contents
- [Abstract]()
- [Introduction]()
- [Beyblade Game]()
- [What is a Game Engine?]()
  - [What Features Should Game Engines Include?]()
- [Photon Unity Networking (PUN)]()
  - [Installing Photon Engine and Connecting to Unity Game Engine]()
- [Multiplayer]()
- [Unity]()
  - [Unity Assets]()
  - [Unity Physics]()
  - [Unity Scripting]()
    - [Why are we using C# for scripting in our project?]()
  - [Unity Animations]()
- [What is Augmented Reality (AR)?]()
  - [History of AR]()
  - [Examples of AR]()
  - [What is Virtual Reality (VR)?]()
  - [Virtual Reality (VR) Vs Augmented Reality (AR)?]()
  - [Advantages and Disadvantages of AR]()
    - [Advantages of AR]()
    - [Disadvantages of AR]()
  - [ARKit]()
  - [ARCore]()
  - [ARKit vs ARCore]()
  - [ARToolKit]()
    - [The History of ARToolKit]()
    - [How ARToolKit Works]()
    - [Advantages of ARToolKit]()
  - [How Pattern Can Be Track?]()
  - [How Trackable Image Pattern Process?]()
 - [What is Artificial Intelligence (AI)?]()
    - [Applications of AI]()
    - [AI in Gaming]()
      - [Techniques and Terms for AI In Games]()
        - [Npc Control]()
        - [Ad Hoc Behavior Authoring]()
    - [AR, AI, and Games Relation]()
- [Conclusion]()
- [References]()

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

## What is A Game Engine?
For the creation of games and multimedia material, game engines are sophisticated and multifaceted tools. Game engines should support a wide range of game development tasks, rendering, physics, audio, animation, artificial intelligence, and UI design. A game engine's primary objective is to abstract typical video game characteristics, enabling the reuse of code and game assets across many titles. [2]

## What Features Should Game Engines Include?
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

## Installing Photon Engine and Connecting to Unity Game Engine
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

## Unity Assets
An asset is any item in a Unity project that is used to build a game or application. Assets can represent visual or audio elements in the project, such as 3D models, textures, motion graphics, sound effects, or music. Assets can also represent more abstract elements such as color gradients, animation masks, or arbitrary text or numeric data for any use.

An asset can come from a file created outside of Unity, such as a 3D Model, audio file, or image. Some asset types can also be created in Unity Editor. Through the Unity Asset Store, creators can create user-generated assets and market them to other video game developers. [10]

## Unity Physics
Unity physics can be simulated to ensure that objects in a Unity project accelerate and respond appropriately to collisions, gravity, and other forces. In Unity, one can choose from a variety of physics engine implementations, including 3D, 2D, object-oriented, and data-oriented options, depending on the needs of the project. [11]

## Unity Scripting

Unity provides three programming languages to its developers: Boo, C#, and Unity JavaScript (commonly referred to as UnityScript). The developers should be able to implement the same content regardless of their preferred language using any one of these scripting languages. [9]

## Why are we using C# for scripting in on our project?
C# is the more popular programming language than the other 2 languages used to create games in the Unity game engine. The C# scripts that power Unity and control every function of the engine are stored in code files. Scripts are still the best way to add unique interactions and actions to a game environment, despite the fact that many new tools now exist that enable developers to create games without them. Since C# can be implemented more easily and more effectively with an object-oriented program, we decided to script our game with C#. [12]

## Unity Animations
Animation features in Unity include retargetable animations, complete runtime control over animation weights, event calling from within the animation playback, complex state machine hierarchies and transitions, blend shapes for facial animations, and many more. In addition, the Animator widget in Unity contains elements that we choose the order of the animations and how, where, and when they play. [13]

![image](https://user-images.githubusercontent.com/57298922/201360253-a9c829bd-8c7e-4ead-9d7e-c301049d6b9a.png)

## What is Augmented Reality (AR)?
Augmented reality (AR) is an enhanced version of the real physical world that is achieved through the use of digital visual elements, sound, or other sensory stimuli and delivered via technology.

One of the main objectives of augmented reality is to draw attention to specific physical world characteristics, understand these characteristics better, and derive clever and approachable insights that may be used in practical contexts. [14]

Augmented reality has started to be used in many fields such as education, security, defense, medicine, game development, and decoration.

## History of AR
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


