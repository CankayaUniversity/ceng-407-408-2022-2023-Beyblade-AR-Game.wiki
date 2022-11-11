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

