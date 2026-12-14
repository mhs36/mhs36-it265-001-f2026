# Game Design Document

>**Game Design Document Outline**

*A game design document is a blueprint from which a game is to be built.  As such, every single detail necessary to build the game should be addressed.  The larger the team and the longer the design and development cycle, the more critical is the need.  For your purpose, the intent is to capture as much as possible of your design.  I want you to think big…bigger than what you are able to develop.  I also want you to be clear about what the software delivers and what the design entails.  My recommendation is that you define the ultimate game and then clarify what it is that you have developed.  If you are finding it too difficult to do that, you may produce two documents.*

## Overview

### Game Concept
Golf if it took place in rounds where the course was procedurally made via the player's direct input by placing tiles or obstacles
### Genre
Golf/Party
### Target Audience
Party and casual players, anyone who's looking for an unserious but also unique experience every time they play.
### Game Flow Summary
Setup and Start: Players start by choosing their first tiles from a pool equal in number to the current player count, attaching those tiles to the course, attaching the goal/end tile, and placing their balls on the starting tile.

Turn Cycle: Each subsequent turn begins by removing the end piece, having players select and place new tiles or obstacles onto the map, and reattaching the end piece before returning to standard golf rules to putt toward the end.

Ending and Outcome: The match concludes after an allocated number of placement turns. Players are ranked by total stroke count from fewest strokes (first place) down through the remaining players.

How does the player move through the game, both through framing interface and the game itself.
For the interface, you simply select tiles you want and they will attach themselves to the end, where you then click quickly again to confirm before everyone else (though you can be strategic about this). When it comes to the ball, there is a strength meter and you hold left click until it is charged to your liking and putt.

### Look and Feel
The game is designed around a lighthearted, unserious party-game atmosphere where players make their own fun and have no reason to rage.
What is the basic look and feel of the game?  What is the visual style?

## Gameplay and Mechanics

### Gameplay
The gameplay revolves around 3 main phases: the choosing phase, the placing phase, and the putting phase. In the choosing phase, the players choose 1 of the tiles or obstacles in the collection pool. After the tiles or obstacles have been collected, the players have to rush to place down the tiles or obstacles, with the positions of the tiles being dictated by whoever clicked fastest. After these two phases occur, the players then get placed on the start tile of the course and must putt their way to the end (where a hole tile is automatically placed after the last placed tile). During setup and each subsequent turn, the pool of selectable tiles or obstacles matches the number of players currently playing, and every new turn starts by removing the end piece before selection and reattaching it once new pieces are placed.
#### Game progression
The game progresses across a set, allocated number of placement turns rather than a fixed static map.

Every turn adds onto the course as players select and attach new tiles or obstacles, making each match play out differently depending on what the players choose and place.
#### Mission/challenge Structure
Players navigate a shared course dynamically constructed and created by all the players.

The challenges stem from how other players place tiles and obstacles to block or complicate your route, as well as the risk of another player's ball hitting yours and, if the game rule is selected, knocking it off the course or into an undesirable spot.
#### Objectives

What are the objectives of the game? The main objective is to make it to the end of the golf course with the fewest amount of strokes, similar to golf. The challenge comes from the way the course is organized and how it may be used to benefit you or be used against you by the other players. Players should aim to engineer the course so they can finish it in as few strokes as possible while sabotaging opponents' chances of winning. Because of that, players can't fully lose; instead, everyone is ranked at the end of the allocated turns from fewest strokes (1st place) to most strokes.

#### Play Flow

How does the game flow for the game player?

Match Start: A number of tiles equal to the player count is offered; players select their first tiles, attach them to the starting tile, attach the goal/end tile, and place their balls on the starting tile.

Placement Round: On every subsequent turn, the goal piece is removed, each player chooses one tile or obstacle from the pool, players place/attach their pieces onto the map, and the goal piece is reattached.

Putting Round: The game follows standard golf rules as players decide where to putt their balls, slowly going towards the goal tile until all players reach the end or exceed the stroke limit.

Match End: Once the set number of placement turns is completed, strokes are tallied, and final rankings are determined by lowest stroke count.

### Mechanics

What are the rules to the game, both implicit and explicit.  This is the model of the universe that the game works under.  Think of it as a simulation of a world, how do all the pieces interact?  This actually can be a very large section.

Golf Rules: During the putting phase, normal golf rules apply and the players putt their ball toward the goal tile and tally strokes until reaching the end or taking too many strokes.

Selection Pool: The number of tiles or obstacles available to pick from per round equals the number of players in the match, and each player selects one piece per turn.

Course: Before each new placement round begins, the end/goal piece is removed so new tiles or obstacles can be attached, and then it is reattached afterward to facilitate an possiblely infinite play area.

#### Physics

How does the physical universe work?

While the tiles and course itself will be floating in "space", the balls and some obstacles will directly be affected by physics. Some obstacles can break apart into pieces which can block paths, while others may push or pull the ball in closer to mess up trajectories. If the game rule is selected, players can even bump into one another as well.

#### Movement
Players move their golf ball across the course by putting it toward the end tile, deciding where to aim and how hard to putt on each turn.
#### Objects

How to pick them up and move them?
Starting Tile: The beginning tile of the course where all players place their balls to start the game.

Goal Tile: The finishing tile attached to the end of the course, which gets removed prior to each placement phase so new tiles can be added, after which the goal tile will be reattached.

Tiles and Obstacles: Course pieces are stored in a side selection zone/pool that players get to pick from and attach to the course to build paths or create hazards.

Golf Ball: The ball each player putts along the course.

#### Actions

Select Piece: Choose one tile or obstacle from the available pool during the choosing phase.

Place Piece: Attach the selected tile or obstacle onto the course map during the placing phase.

Putt Ball: Aim and hit the golf ball toward the end tile using a power bar.

#### Combat

There isn't always combat, but if the game rule is selected where you can collide with players, putting into one another can be used as combat or even strategy.

#### Economy - N/A

What is the economy of the game? How does it work?

#### Screen Flow - 

There are really only 3 screens: the one where you place tiles or obstacles on the course, the one where you select tiles or obstacles, and the one where you putt the ball.

### Game Options

What are the options and how do they affect gameplay and mechanics?
Power Bar Sensitivity: Adjustable sensitivity for the putting power bar in the digital version.

Custom Piece Filtering: Ability to remove specific tiles or obstacles from play to fit a player's needs or playstyle.

Scoreless Mode: Option to ignore stroke scores and keep adding tiles and obstacles until all pieces are used up.

Player Collision: Option to let players collide with one another to make the game less casual if desired.


### Replay and Savings - N/A

### Cheats and Easter Eggs

## The Story, Setting, and Character

### Story and Narrative - N/A

Includes back story, plot elements, game progression, and cut scenes.  Cut scenes descriptions include the actors, the setting, and the storyboard or script.

### Game World

#### General look and feel of the World
The course and tiles float in "space" within a lighthearted, unserious party-game world.
#### Areas

Course: The modular play area anchored by the starting tile and the end tile, which players can add onto, expanding the size as players keep adding tiles and obstacles between them.

Selection Pool: A separate area off to the side of the course holding the usable tiles and obstacles available which the players can pick from.

### Characters - N/A

Each character should include the back story, personality, appearance, animations, abilities, relevance to the story and relationship to other characters.

## Levels - N/A

### Playing Levels - N/A

Each level should include a synopsis, the required introductory material (and how it is provided), the objectives, and the details of what happens in the level.  Depending on the game, this may include the physical description of the map, the critical path that the player needs to take, and what encounters are important or incidental.

### Training level - N/A

## Interface

### Visual System

If you have a HUD, what is on it?  What menus are you displaying? What is the camera model?

The main hud would include a putting power bar and score. Other screens would havbe ready states for if the players have chosen their piece and if they've placed it.

### Control System

How does the game player control the game?   What are the specific commands?

Tile/Obstacle Selection & Placement: Clicking to choose and place tiles or obstacles onto the course where placement priority is determined in order of who clicks fastest.

Putting: Shot strength via the adjustable-sensitivity power bar.

### Audio, Music, Sound Effects

There will be simple sounds for putting and placing or choosing pieces

### Help System N/A

## Artificial Intelligence

### Opponent and Enemy AI - N/A

The active opponent that plays against the game player and therefore requires strategic decision making.

### Non-combat and Friendly Characters - N/A

### Support AI - N/A

Player and Collision Detection, Path-finding.

## Technical

### Target Hardware

Anything, from mobile to browser to PC to Console.

### Development Hardware and Software (including game engine)
Unity.
### Network requirements - N/A

## Game Art

Key assets, how they are being developed.  Intended style.

Source: [cs.unc.edu](http://wwwx.cs.unc.edu/Courses/comp585-s11/585GameDesignDocumentTemplate.docx)
