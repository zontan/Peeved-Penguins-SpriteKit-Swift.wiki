## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
Use a penguin-throwing catapult to destroy seals and complete ice-themed levels.

#### Gameplay Mechanics
To fire the penguin, the player pulls back on the catapult arm, with the penguin being thrown farther the further back the lever is pulled. The thrown penguin will collide and destroy obstacles and seals. The game is single-player and realtime.

#### Level Design
A typical level will contain some structures made of ice blocks, with seals scattered among or on top of them. 

[Back to top ^](#)

---

### Technical

#### Scenes
* Main Menu
* Game Screen
* Levels

#### Controls/Input
Touch controls - the player must tap and hold on the catapult, and then can move their touch to pull the catapult back. When they raise their finger, the catapult flings the penguin forward.
Also there are buttons.

#### Classes/SKS
* Classes
  * MainMenu - handles main menu controls
  * GameScene - handles player input and physics callbacks
  * GameViewController - responsible for setting up the game and transitions
* SKS
  * GameScene.sks - main game with catapult
  * MainScene.sks - main menu scene
  * Levelx.sks - one scene for each level of the game
  * Penguin.sks - the throwable adorable penguins
  * Seal.sks - the killable evilable seals
  * Effects - some kind of death effect for seals

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your game_
* Write design document (this file is recursive)
* Figure out what the game scene will look like
* Source art

#### Week 2
_finishing a playable build_
* Build a basic static game scene
* Build the penguin and seal objects

#### Week 3
* Add physics to the game scene
* Create a test level
* Make a working catapult arm

#### Week 4
* Adjust physics to make everything feel nice
* Playtest! Give to everyone everywhere
* Create main menu
* Start adding new levels

#### Week 5
_starting the polish_
* Make level switching smooth and automatic
* Make finishing all the levels satisfying
* Animations/effects

#### Week 6
_submitting to the App Store_
* High score?
* Magic?
* Social stuff?
* Evil marketing

[Back to top ^](#)