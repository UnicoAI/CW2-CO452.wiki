
# Welcome to the METAUNIVERSE Game
# CO452 Group Project!
# GAME TITLE:   METAUNIVERSE

**AUTHORS:**           
Name:     Marius Boncica    Bucks New ID: 22045429    
Name:    Martin Konecky     Buck New ID: 22045464


# GitHub Repository:   [CW2-CO452/Game1 at main · UnicoAI/CW2-CO452 (github.com)](https://github.com/UnicoAI/CW2-CO452/tree/main/Game1)
# GitHub WIKI:                 [METAUNIVERSE GAME CO452 CW2 · UnicoAI/CW2-CO452 Wiki (github.com)](https://github.com/UnicoAI/CW2-CO452/wiki/METAUNIVERSE-GAME-CO452-CW2)
 # WEB PRESENTATION
[Click to View](https://sway.office.com/b0bCY49GeHyZSwiB?ref=Link)
https://sway.office.com/b0bCY49GeHyZSwiB?ref=Link&loc=play
#  Video Metauniverse Game Playing:
**[Click to view**](https://youtu.be/RnkUMHaQTeg)

https://screencast-o-matic.com/watch/c0Vq2kVwKKW
<img width="533" alt="galaxy1" src="https://user-images.githubusercontent.com/102974083/213534324-c810a87b-125d-420c-81e9-60313dd3b739.png">
#  GAME TITLE

##** METAUNIVERSE**
**Contributors: Marius Boncica and Martin Konecky**
**PR1 Group Project** – CO452 Programming Concepts
Video **Metauniverse** Game Playing:       
https://youtu.be/RnkUMHaQTeg

## INTRODUCTION

METAUNIVERSE Game is about protecting the earth from the aliens and approaching steroids.
It is a 2D green foot game, but we animated the objects to approach a 3D visual aspect. 
Game contains three levels:
1METAUNIVERSE GALAXY VIEW:
Player will navigate space to shoot aliens.
When in touch with Sun effects are created and text alert pop up to press Spacebar.
The game is limited to 1 minute playing.
It is a good start to accommodate user for the next level use of control commands.

2 METAUNIVERSE SINGLE PLAYER: 
User will need to shoot aliens and collect boosters to increase movement speed.
A certain number of points are necessary to destroy the approaching asteroid.
Animation effects starts when touching asteroid.
Text Alert will pop up if player reach enough power to destroy the asteroid.
Text Alert Actions Executed
We use Simple timer to limit the time playing to 1 minute.

3 METAUNIVERSE MULTIPLAYER
User will need to shoot aliens and collect boosters to increase movement speed.
A certain number of points are necessary to destroy the approaching asteroid.
Text Alert will pop up if player reach enough power to destroy the asteroid.
Text Alert Actions Executed
We use Simple timer to limit the time playing to 1 minute.


## DESIGN CONSIDERATION

### MAPPING
At the start at the game, we design a map of the space and being a group project, we decide to contain all the objects created to design the map into an array and create a map using index of array to add objects on screen map.
We start collecting images and create new animations in photoshop.
We used of the import of the Gif Image class to scale the gif images and used them frame by frame.

## STRUCTURE

### WORLD CLASS
The game contains 7 Worlds classes:
Menu class was created for start game menu and contains button (objects) that redirect on click event user to other worlds classes as:
Galaxy Class—contains instruction and button to redirect to WorldLevel1 Class which is a single player galaxy navigation and aliens shooting game 
Galaxy2ndLevel Class-- contains instruction and button to redirect to Single Class which is a single player Asteroid removal target game.
Galaxy3rdLevel Class-- contains instruction and button to redirect to World Class which is a multiplayer player Asteroid removal target game.

<img width="355" alt="classeshierarchy" src="https://user-images.githubusercontent.com/102974083/213534891-4e10d590-5cf7-49a7-82f2-4605590aac20.png">


<img width="119" alt="world classes" src="https://user-images.githubusercontent.com/102974083/213534972-78231439-7092-463f-a64d-2995d0a9af83.png">

### ACTORS
After creating the map, we create the actors as players, enemies and objects floating. 
<img width="140" alt="actor classes" src="https://user-images.githubusercontent.com/102974083/213535066-e30418cb-e4e0-4470-883c-4bc05cda2f72.png">

### PLAYERS CLASSES

Player1 class
Player2 class
Player Single class
Plane class extends Scroll Actors class. 
All players classes contain Constructor methods to scale image, methods to shoot (by creating objects on click event or key pressed event), removal of other objects if are touching and methods to increase/ decrease score if are touching specific objects

### ENEMIES AND OTHER OBJECTS 
Enemy class – contains methods to remove object if is touching instances of projectile. Class or if are touching player. Class
Projectile classes that contain methods to remove at edge or when touching enemies
Sun, Earth, Asteroid, Step1 classes are created to populate the map and touching behaviours with player classes or projectile classes are inserted 
Prize, speed Booster classes were created to give opportunity to the player to collect points or to increase speed if are touching or shooting them.

### COUNTER AND SPEED
We use counter class to keep record of the points earn and we create text speed record menu for each player.
They are updating using methods described in players classes.

<img width="78" alt="imports" src="https://user-images.githubusercontent.com/102974083/213535400-41950ad6-5161-4aee-8326-ca36fdb58deb.png">
<img width="110" alt="scrollactors classes" src="https://user-images.githubusercontent.com/102974083/213535460-bcfabff6-346d-43d5-b7e5-4ceec6f3eb20.png">

##DEVELOPMENT OF THE GAME AND PROBLEM SOLVING

During the development and evaluating the game processes we encounter some issues with the Gif Images creating a java heap memory space error.
Problem was solved by using PNG images and create a method to turn and rotate and speed the image and achieve the look alike 3D model.
We add extra functionality to the menu by creating additional classes for each level that will inform user about instructions and control keys.

## DEMONSTRATION OF GAMEPLAY AND TESTING

### VIDEO METAUNIVERSE 
We record our screen while playing all 3 levels of the game and the demonstration can be viewed at this link:
Video Metauniverse Game Playing Version1 :       
https://screencast-o-matic.com/watch/c0Vq2kVwKKW
Video Metauniverse Game Playing Version 2( Latest Version):
https://youtu.be/RnkUMHaQTeg
<iframe width="560" height="315" src="https://www.youtube.com/embed/RnkUMHaQTeg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

We took screenshots of the game to demonstrate that the gamed passed the testing and is fully functional.
**Menu Enter World**
<img width="960" alt="MetaUniverse Menu" src="https://user-images.githubusercontent.com/102974083/213535838-3013bc64-302a-44c5-843b-6d3f72d761c0.png">
**Galaxy view intro**
<img width="680" alt="galaxy inro" src="https://user-images.githubusercontent.com/102974083/213535928-7b1d369f-4ef9-4c45-8471-833eb506bd0e.png">
**Play**
<img width="533" alt="galaxy1" src="https://user-images.githubusercontent.com/102974083/213535981-44fba271-7490-423a-b53d-ca302c1eb1ae.png">
Alert and instructions
<img width="597" alt="Galaxy Asteroid" src="https://user-images.githubusercontent.com/102974083/213827270-76a030f8-7851-4fd3-a6d6-d8e0a44dde69.png">
Remove Asteroid

**Single Player Intro**
<img width="683" alt="SingleplayerIntro" src="https://user-images.githubusercontent.com/102974083/213536079-c924bacc-056a-4c9f-a4c0-a5ff57f3aebf.png">
**Play**
<img width="673" alt="singleplayer1" src="https://user-images.githubusercontent.com/102974083/213536179-43142281-5ee0-4018-83d3-11d20b197828.png">
Alert and instructions
<img width="688" alt="single alert" src="https://user-images.githubusercontent.com/102974083/213827321-d6b8cbae-9c5b-4497-9f94-e64c9b5407b4.png">
Asteroid Removed
<img width="673" alt="singleplayer2 removed asteroids" src="https://user-images.githubusercontent.com/102974083/213827344-38762118-2b15-4051-9548-5bc403246fc6.png">

**Multiplayer Intro**
<img width="685" alt="Level3 Intro Multiplayer" src="https://user-images.githubusercontent.com/102974083/213536291-9ac6c23c-d24c-4111-933e-e0b71fc0e03b.png">
**Play**
<img width="683" alt="Multiplayer 1" src="https://user-images.githubusercontent.com/102974083/213536348-acce729b-72a9-4687-82b1-d11601210823.png">
<img width="668" alt="MULTIPLAYER2 ASTEROID REMOVED" src="https://user-images.githubusercontent.com/102974083/213536371-d5d77fec-1c33-4160-8ce7-8e77d905209a.png">
Alert and Instructions
<img width="678" alt="multiplayer alert" src="https://user-images.githubusercontent.com/102974083/213827394-c1f2b68e-4a94-486d-87cd-be1d08519089.png">

<img width="668" alt="multiplayer press space" src="https://user-images.githubusercontent.com/102974083/213827399-4d95c3bb-eff9-48d9-bc26-8c7df63fba6a.png">
Asteroid Removed
<img width="668" alt="MULTIPLAYER2 ASTEROID REMOVED" src="https://user-images.githubusercontent.com/102974083/213827418-a55530c4-ff75-40b7-a24f-eb632927e021.png">

## EVALUATION

The Metauniverse Game project was a challenging task because we had to develop the game for the 1st time using green foot and to create a game that respect all members ideas.
It was challenging but we both enjoyed the journey to the end of it even if involved a lot of research about Green foot and learning how to use java and use pre made green foot methods inside our classes.
More likely there are thinks that we can improve but that will need us to gain more experience coding in green foot and discover different methods and effects that we can create by spending more time on testing code variables.







