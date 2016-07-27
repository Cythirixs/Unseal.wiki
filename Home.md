Welcome to the Eyes Open wiki!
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
Draw symbols to destroy monsters to progress through the forest

#### Gameplay Mechanics
A shape or symbol will appear on screen, use your finger to draw the same shape, this is the core game mechanic. Change to different spells by toggling buttons to destroy certain types of monsters. 

#### Level Design
Endless dungeon like game where the game gets harder and harder as the monsters get stronger and increase in number, you must draw faster and faster to keep up with the swarms of monsters.

[Back to top ^](#)

---

### Technical

#### Scenes
* Main Menu 
* GameScene

#### Controls/Input
* Use buttons to access game scenes and main menu along with options 
* In game play use finger to draw the shapes that are displayed on screen to kill monsters
* toggle buttons to change spells

#### Classes/SKS
* Classes
    * Views
      * GameViewController 
      * GameScene  
      * MainScene
      * EntityManager 

    * Gesture
      * DrawView 
      * DrawingHandler 
      * Lightning
            * LightningGestureRecognizer
      * V
            * VFit
            * VGestureRecognizer
      * Infinity
            * InfinityFit
            * InfinityGestureRecognizer
      * Hourglass
            * HourglassFit
            * HourglassGestureRecognizer
      * Leaf
            * LeafGestureRecognizer
      * Line
            * LineFit
            * HorizontalGestureRecognizer
            * VerticalGestureRecognizer
      * Circle
            * CircleFit
            * CircleGestureRecognizer
    * Entities
     * EntityManager
     * Monster
     * Sprout
     * Flower
     * Mushroom
     * Froguana
     * Eye

* SKS

  * Scenes
        * Main Scene
        * Game Scene
  * Entities
        * MobActions
        * Flower
        * Sprout
        * Froguana
        * cursor
        * Eye
  * Spells
        * SpellActions
        * Spell1
        * Spell2
        * Spell3
        * Spell4
        * Spell5
 
[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_finishing a playable build_
* Code Symbol Classes, at least finish one, maybe only do one.
* Start game scene

#### Week 2
* [goals for the week]
* Code more symbols
* Finish basic core game mechanics
* Do Main Scene
* Start on characters (monsters, poison bottles, etc.)

#### Week 3
* [goals for the week, should be finishing all core gameplay]
* Finish core gameplay
* have completed 
* play test with some subjects 

#### Week 4
_starting the polish_
* [goals for the week]
* Main Menu scene
* more polishing and stuff

#### Week 5
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]
* more polish

[Back to top ^](#)