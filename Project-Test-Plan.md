
# Test Plan, Test Design Specifications, and Test Cases for Beiburedo AR Game

## 1. INTRODUCTION

### 1.1 Version Control

Version No | Description of Changes | Date
-- | -- | --
1.0 | First Version | 13 March, 2023

### 1.2 Overview
The user interface, controls, and game mechanics specified in the SRS document in this document will be tested.

### 1.3 Scope
This document contains the test plan of the use cases. In this document, we have provided information on what our test criteria will be and how we will apply them.

### 1.4 Terminology

Term | Definition
-- | --
AI | Artificial Intelligence
GUI | Graphical User Interface
MPM | Multiplayer Mode
PUN | Photon Networking
SPM | Single Player Mode
SRS | Software Requirements Specification
SDD | Software Design Document
TC | Test Case
TP | Test Plan

## 2. FEATURES TO BE TESTED
In this section, we will provide general information about the features to be tested

### 2.1 Graphical User Interface (GUI)
The graphical user interface is used in this project and consists of four main parts. These are singleplayer mode, multiplayer mode, customization, and options. The player interacts with the game through the interface. The interface includes components such as text, buttons, and an input area.

### 2.2 Multiplayer Mode (MPM)
This part includes test cases and a test plan for Multiplayer Mode. The multiplayer mode has objects like other players and interfaces like the main menu. These requirements will be tested later in the document. 

### 2.3 Augmented Reality Implementation (ARI)
This part includes test cases and a test plan for Augmented Reality Implementation. The augmented reality implementation has an interactive experience that combines the real world and computer-generated content. These requirements will be tested later in the document. 

## 3. FEATURES NOT TO BE TESTED
Singleplayer mode has not been tested because AI isn't implemented yet.

## 4. ITEM PASS/FAIL CRITERIA
All medium and high-priority criteria that pass and fail in the project, are explained briefly. Details about these criteria can be found in the following part.

### 4.1 Exit Criteria
● 100% of the test cases are executed

● 90% of the test cases passed

● All High and Medium Priority test cases passed

## 5. REFERENCES
- [Software Requirements Specification (SRS)](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Beyblade-AR-Game/wiki/Software-Requirement-Specification-(SRS))

- [Software Design Description (SDD)](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Beyblade-AR-Game/wiki/Software-Design-Description-(SDD))

## 6. TEST DESIGN SPECIFICATIONS

### 6.1 Graphical User Interface (GUI)
#### 6.1.1 Subfeatures to be tested

##### 6.1.1.1 Login Button (GUI.LGN_BTN)
When the player enters any name and clicks the login button, player goes to the main menu.

##### 6.1.1.2 Quick Match Button (GUI.QM_BTN)
Players can go to the mode selection menu.

##### 6.1.1.3 Play Multiplayer Mode (GUI.MPL_MOD)
Players play the multiplayer mode by clicking this button.

##### 6.1.1.4 Swipe Left Button (GUI.SL_BTN)
Players swipe to the left to select the beyblade.

##### 6.1.1.5 Swipe Right Button (GUI.SR_BTN)
Players swipe to the right to select the beyblade.

##### 6.1.1.6 Back Button (GUI.BCK_BTN)
Players can go back to the lobby.

##### 6.1.1.7 Select Button (GUI.SLC_BTN)
Players selects the beyblade in the middle of the screen.

#### 6.1.1.8 Re-Select Button (GUI.RES_BTN)
Players can change their beyblade after selecting a beyblade.

#### 6.1.1.9 Battle Button (GUI.BTL_BTN)
Players enters beyblade arena environment.

#### 6.1.1.10 Quit Match Button (GUI.QM_BTN)
Players can go back to the lobby.

#### 6.1.1.11 Adjust AR Environment Mode (GUI.AEM_MOD)
Players adjust the environment of augmented reality.

#### 6.1.1.12 Arena Scale Slider (GUI.ASS_SLD)
Players can change the size of battle arena.

#### 6.1.1.13 Place Button (GUI.PLC_BTN)
Players can place the battle arena into the real-life space.

#### 6.1.1.14 Adjust Button (GUI.ADJ_BTN)
Players can go back to the Adjust AR Environment Mode menu.

#### 6.1.1.15 Search for Games Button (GUI.SFG_BTN)
Players can join a random lobby created by Photon.

#### 6.1.1.16 Speed Up Button (GUI.SPE.BTN)
User gains a short-term speed to the beyblade by using the speed-up button.
#### 6.1.1.17 Health Button (GUI.HP.BTN)
User permanently increases the Beyblade's health by using the health boost button.
#### 6.1.1.18 Shield Button (GUI.SHD.BTN)
User gains a temporary shield of the beyblade by using the shield button.
#### 6.1.1.19 Slow Button (GUI.SLW.BTN)
User uses the slow button to temporarily slow the opponent's beyblade.


### 6.1.2 GUI Test Cases
TC ID | REQUIREMENTS | PRIORITY | CASES DESCRIPTION
-- | -- | -- | -- | 
GUI.LGN_BTN | - | H | The player is taken to the main menu after entering any name and pressing the login button.
GUI.QM_BTN | - | M | The mode selection menu is accessible to users.
GUI.MPL_MOD | - | M | Players play the multiplayer mode by clicking this button.
GUI.SL_BTN | - | M | Players swipe to the left to select the beyblade.
GUI.SR_BTN | - | H |Players swipe to the right to select the beyblade.
GUI.BCK_BTN | - | M | Players can go back to the lobby.
GUI.SLC_MOD | - | M | Players selects the beyblade in the middle of the screen.
GUI.RES_BTN | - | M | Players can change their beyblade after selecting a beyblade.
GUI.BTL_BTN | - | H |Players swipe to the right to select the beyblade.
GUI.QM_BTN | - | M | Players can go back to the lobby.
GUI.AEM_MOD | - | M | Players adjust the environment of augmented reality.
GUI.ASS_SLD| - | M | Players can change the size of battle arena. 
GUI.PLC_BTN | - | M | Players can place the battle arena into the real-life space.
GUI.ADJ_BTN | - | M | Players can go back to the Adjust AR Environment Mode menu.
GUI.SFG_BTN| - | M | Players can join a random lobby created by Photon.
## 6.2 Multiplayer (MPL)

### 6.2.1  Subfeatures to be tested

#### 6.2.1.1 Play Beyblade with Joystick (MPL_MOD.JOY)
The player can play the current multiplayer scene in the battle arena with joystick movements.

TC ID | REQUIREMENTS | PRIORITY | CASES DESCRIPTION
-- | -- | -- | -- | 
MPL_MOD.JOY | - | H | The user can use joystick motions to play the current multiplayer scene in the battle arena.
GUI.SPE.BTN | - | L | User gains a short-term speed to the beyblade by using the speed-up button.
GUI.HP.BTN | - | L | User permanently increases the Beyblade's health by using the health boost button.
GUI.SHD.BTN | - | L | User gains a temporary shield of the beyblade by using the shield button.
GUI.SLW.BTN | - | L | User uses the slow button to temporarily slow the opponent's beyblade.

# 7. DETAILED TEST CASES

## 7.1 GUI.LGN_BTN
| TC ID | GUI.LGN_BTN |
| :--- | :--- |
| Purpose | The button which enables the player to enter the game. |
| Requirements | ? |
| Priority | H |
| Estimated Time Needed | 2 Minutes? |
| Dependency | None |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li></ul>
| Cleanup | Exit the game. |


## 7.2 GUI.QM_BTN
| TC ID | GUI.QM_BTN |
| :--- | :--- |
| Purpose | Players can go to the mode selection menu. |
| Requirements | 6.1.1.1 |
| Priority | M |
| Estimated Time Needed | 2 Minutes? |
| Dependency | GUI.LGN_BTN should be passed |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li></ul>  |
| Cleanup | Return main menu. |


## 7.3 GUI.MPL_MOD
| TC ID | GUI.MPL_MOD |
| :--- | :--- |
| Purpose | Players play the multiplayer mode by clicking this button. |
| Requirements | 6.1.1.2 |
| Priority | M |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.QM_BTN should be passed |
| Setup | None |
| Procedure |  <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Press Quick Match Button</li></ul>   |
| Cleanup | Return to the main menu. |



## 7.4 GUI.SL_BTN
| TC ID | GUI.SL_BTN |
| :--- | :--- |
| Purpose | Players swipe to the left to select the beyblade. |
| Requirements | 6.1.1.3 |
| Priority | M |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.MPL_MOD should be passed(Single Player button will be added)|
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Press Quick Match Button</li><li>[A04] Press Multipler/Single Player Button  </li>  </ul> |
| Cleanup | Return to the main menu. |


## 7.5 GUI.SR_BTN
| TC ID | GUI.SR_BTN |
| :--- | :--- |
| Purpose | Players swipe to the right to select the beyblade. |
| Requirements | 6.1.1.3 |
| Priority | H |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.MPL_MOD should be passed(Single Player button will be added) |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Press Quick Match Button</li><li>[A04] Press Multipler/Single Player Button  </li></ul> |
| Cleanup | Return to the main menu. |




## 7.6 GUI.BCK_BTN
| TC ID | GUI.BCK_BTN |
| :--- | :--- |
| Purpose | Players can go back to the lobby. |
| Requirements | 6.1.1.2 |
| Priority | M |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.LGN_BTN should be passed. |
| Setup | None |
| Procedure |  <ul><li>[A01] Open the game </li><li>[A02] Login the game</li></ul>  |
| Cleanup | Return to the main menu. |



## 7.7 GUI.SLC_BTN
| TC ID | GUI.SLC_BTN |
| :--- | :--- |
| Purpose | Players selects the beyblade in the middle of the screen. |
| Requirements | 6.1.1.3 |
| Priority | M |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.MPL_MOD should be passed.(Single player will be added) |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Multiplayer/SinglePlayer selected</li></ul>  |
| Cleanup | Return to the main menu. |



## 7.8 GUI.RES_BTN
| TC ID | GUI.RES_BTN |
| :--- | :--- |
| Purpose | Players can change their beyblade after selecting a beyblade. |
| Requirements | 6.1.1.7 |
| Priority | M |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.SLC_BTN should be passed. |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Multiplayer/SinglePlayer selected</li><li>[A04] Select Button pressed.</li></ul> |
| Cleanup | Return to the main menu. |



## 7.9 GUI.BTL_BTN
| TC ID | GUI.BTL_BTN |
| :--- | :--- |
| Purpose | Players enters beyblade arena environment. |
| Requirements | 6.1.1.7 |
| Priority | M |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.SLC_BTN should be passed. |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Multiplayer/SinglePlayer selected</li><li>[A04] Select Button pressed.</li></ul> |
| Cleanup | Return to the main menu. |



## 7.10 GUI.QM_BTN
| TC ID | GUI.QM_BTN |
| :--- | :--- |
| Purpose | Players can go back to the lobby. |
| Requirements | 6.1.1.9 |
| Priority | M |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.BTL_BTN should be passed. |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Multiplayer/SinglePlayer selected</li><li>[A04] Select Button pressed.</li><li> [A05] Battle Button pressed.</li></ul> |
| Cleanup | Return to the main menu. |


## 7.11 GUI.AEM_MOD
| TC ID | GUI.AEM_MOD |
| :--- | :--- |
| Purpose | Players adjust the environment of augmented reality. |
| Requirements | 6.1.1.9 |
| Priority | M |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.BTL_BTN should be passed. |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Multiplayer/SinglePlayer selected</li><li>[A04] Select Button pressed.</li><li> [A05] Battle Button pressed.</li></ul> |
| Cleanup | Return to the main menu. |


## 7.12 GUI.ASS_SLD
| TC ID | GUI.ASS_SLD |
| :--- | :--- |
| Purpose | Players can change the size of battle arena. |
| Requirements | 6.1.1.9 |
| Priority | M |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.BTL_BTN should be passed. |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Multiplayer/SinglePlayer selected</li><li>[A04] Select Button pressed.</li><li> [A05] Battle Button pressed.</li></ul> |
| Cleanup | Return to the main menu. |




## 7.13 GUI.PLC_BTN
| TC ID | GUI.PLC_BTN |
| :--- | :--- |
| Purpose | Players can place the battle arena into the real-life space. |
| Requirements | 6.1.1.11 |
| Priority | M |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.BTL_BTN should be passed. |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Multiplayer/SinglePlayer selected</li><li>[A04] Select Button pressed.</li><li> [A05] Battle Button pressed.</li></ul> |
| Cleanup | Return to the main menu. |



## 7.14 GUI.ADJ_BTN
| TC ID | GUI.ADJ_BTN |
| :--- | :--- |
| Purpose | Players can go back to the Adjust AR Environment Mode menu.|
| Requirements | 6.1.1.11 |
| Priority | M |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.AEM_BTN should be passed. |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Multiplayer/SinglePlayer selected</li><li>[A04] Select Button pressed.</li><li> [A05] Battle Button pressed.</li><li>[A06] AR Environment Mode passed.</li></ul>|
| Cleanup | Return to the main menu. |


## 7.15 GUI.SFG_BTN
| TC ID | GUI.SFG_BTN |
| :--- | :--- |
| Purpose | Players can join a random lobby created by Photon.|
| Requirements | 6.1.1.14  |
| Priority | M |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.BTL_BTN should be passed. |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Multiplayer/SinglePlayer selected</li><li>[A04] Select Button pressed.</li><li> [A05] Battle Button pressed.</li></ul> |
| Cleanup | Return to the main menu. |

## 7.16 GUI.SPE.BTN
| TC ID | GUI.SPE.BTN |
| :--- | :--- |
| Purpose | User gains a short-term speed to the beyblade by using the speed-up button.|
| Requirements | 6.1.1.15  |
| Priority | L |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.SFG_BTN should be passed. |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Multiplayer/SinglePlayer selected</li><li>[A04] Select Button pressed.</li><li> [A05] Battle Button pressed.</li><li> [A06] Search Game Button pressed.</li></ul> |
| Cleanup | Return to the main menu. |

## 7.17 GUI.HP.BTN
| TC ID | GUI.HP.BTN |
| :--- | :--- |
| Purpose | User permanently increases the Beyblade's health by using the health boost button.|
| Requirements | 6.1.1.15  |
| Priority | L |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.SFG_BTN should be passed. |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Multiplayer/SinglePlayer selected</li><li>[A04] Select Button pressed.</li><li> [A05] Battle Button pressed.</li><li> [A06] Search Game Button pressed.</li></ul> |
| Cleanup | Return to the main menu. |

## 7.18 GUI.SHD.BTN
| TC ID | GUI.SHD.BTN |
| :--- | :--- |
| Purpose | User gains a temporary shield of the beyblade by using the shield button.|
| Requirements | 6.1.1.15  |
| Priority | L |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.SFG_BTN should be passed. |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Multiplayer/SinglePlayer selected</li><li>[A04] Select Button pressed.</li><li> [A05] Battle Button pressed.</li><li> [A06] Search Game Button pressed.</li></ul> |
| Cleanup | Return to the main menu. |

## 7.19 GUI.SLW.BTN
| TC ID | GUI.SLW.BTN |
| :--- | :--- |
| Purpose | User uses the slow button to temporarily slow the opponent's beyblade.|
| Requirements | 6.1.1.15  |
| Priority | L |
| Estimated Time Needed | 2 Minutes |
| Dependency | GUI.SFG_BTN should be passed. |
| Setup | None |
| Procedure | <ul><li>[A01] Open the game </li><li>[A02] Login the game</li><li>[A03] Multiplayer/SinglePlayer selected</li><li>[A04] Select Button pressed.</li><li> [A05] Battle Button pressed.</li><li> [A06] Search Game Button pressed.</li></ul> |
| Cleanup | Return to the main menu. |

# 8. Test Plan Results

## Individual Test Results

TC ID | PRIORITY | DATE RUN | RUN BY | RESULT | CASES DESCRIPTION
-- | -- | -- | -- | -- | -- |
GUI.LGN_BTN | H | 15.05.2023 | Ayşe ÖZTAN | Pass | The player is taken to the main menu after entering any name and pressing the login button.
GUI.QM_BTN | M | 15.05.2023 |Ayşe ÖZTAN |Pass |The mode selection menu is accessible to users.
GUI.MPL_MOD | M | 15.05.2023 |Ayşe ÖZTAN |Pass |Players play the multiplayer mode by clicking this button.
GUI.SL_BTN | M | 15.05.2023 |Ayşe ÖZTAN |Pass |Players swipe to the left to select the beyblade.
GUI.SR_BTN | H |15.05.2023 |Ayşe ÖZTAN |Pass |Players swipe to the right to select the beyblade.
GUI.BCK_BTN | M | 15.05.2023 |Ayşe ÖZTAN |Pass |Players can go back to the lobby.
GUI.SLC_MOD | M | 15.05.2023 |Ayşe ÖZTAN |Pass |Players selects the beyblade in the middle of the screen.
GUI.RES_BTN  | M | 15.05.2023 |Ayşe ÖZTAN |Pass |Players can change their beyblade after selecting a beyblade.
GUI.BTL_BTN  | H |15.05.2023 |Ayşe ÖZTAN |Pass |Players swipe to the right to select the beyblade.
GUI.QM_BTN | M | 15.05.2023 |Ayşe ÖZTAN |Pass |Players can go back to the lobby.
GUI.AEM_MOD  | M | 15.05.2023 |Ayşe ÖZTAN |Pass |Players adjust the environment of augmented reality.
GUI.ASS_SLD | M | 15.05.2023 |Ayşe ÖZTAN |Pass |Players can change the size of battle arena. 
GUI.PLC_BTN  | M | 15.05.2023 |Ayşe ÖZTAN |Pass |Players can place the battle arena into the real-life space.
GUI.ADJ_BTN | M | 15.05.2023 |Ayşe ÖZTAN |Pass |Players can go back to the Adjust AR Environment Mode menu.
GUI.SFG_BTN | M | 15.05.2023 |Ayşe ÖZTAN |Pass |Players can join a random lobby created by Photon.
GUI.SPE.BTN | L | 15.05.2023 |Ayşe ÖZTAN |Pass |User gains a short-term speed to the beyblade by using the speed-up button.
GUI.HP.BTN | L | 15.05.2023 |Ayşe ÖZTAN |Pass |User permanently increases the Beyblade's health by using the health boost button.
GUI.SHD.BTN | L | 15.05.2023 |Ayşe ÖZTAN |Pass |User gains a temporary shield of the beyblade by using the shield button.
GUI.SLW.BTN | L | 15.05.2023 |Ayşe ÖZTAN |Pass |User uses the slow button to temporarily slow the opponent's beyblade.

## Summary of Test Results

Priority | Number of TCs | Executed | Passed 
-- | -- | -- | --
High | 3 | 3 | 3
Medium | 12 | 12 | 12
Low | 4 | 4 | 4
Total | 19 | 19 | 19