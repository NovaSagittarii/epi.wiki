## Welcome to the CtF wiki!

### About
This is a algorithm challenge in which participants design an algorithm that multiple entities (a team) will operate under to capture the opponent's flag.

### Rules
* You are allowed to read from **ALL** properties of Entity.  
* You are allowed to read from **ALL global variables except for "entities"**  
* You are allowed create any integer variables of reasonable amount.  
* You are allowed to use (call functions) **ALL** properties of (this) Entity.  
* You are allowed set/modify **ONLY** the 'RAM' property of Entity and integer variables you have created.  
* You are allowed to use 'Math' and other ES5 JS functions.  
* You are NOT allowed to set/modify variables outside (this) Entity.  
* You are NOT allowed to draw to canvas.   
* You are NOT allowed set/modify properties of Entity other than 'RAM'.  
* You are NOT allowed use functions other than 'Math', ES5 JS functions, and properties of (this) Entity.

Note: You can either create and use properties of Entity.RAM or create and use variables of your own.

### Participant Instructions
In order to start, please Find (Ctrl+F) `@HERE` to go to the area with the algorithms.
You may clear out all existing previous examples, or simply comment them.

You will be writing an algorithm that will be run by all Entities that are on your team.

## Game Mechanics
_Note: "You" in this case refers to the Entity that is running the algorithm)_

* All players have the same base stats. However, traveling at a faster speed will more quickly use up all of one's stamina. Additionally, using up stamina will slowly build up fatigue which limits the maximum distance one can travel.
* While in enemy territory, you will be able to be captured by any enemy that makes contact with you.
* While you are in friendly territory, you will be able to capture any trespassing enemy by making contact with them. If they possess a flag, it will be returned to the flaghouse it was stolen from (at least it should).
* Each round will last 10kf. (10,000 frames)

### Flaghouse Mechanics
* All flaghouses have an active barrier surrounding them, mainly to prevent the enemy from just sitting on it (making it impossible to grab)
* This barrier is only active while the flaghouse still possesses a flag.
* You will be able to pass the barrier of the enemy flaghouse, but will be blocked by the flaghouse of your own team.
* You can take the flag by simply becoming in contact with the flag (in the center), however this will remove the barrier and you will have to reach friendly territory (and score a point) before you get captured.

### Capture Mechanics
* You will enter the captured state `(this.alive = false)` if you are captured by the enemy.
* During the captured state, you will not be able to control your movements, but you will simply walk towards the jailhouse.
* In order to be free your captured teammates, you must reach the jailhouse, without being captured.