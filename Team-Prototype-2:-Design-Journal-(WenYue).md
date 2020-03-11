## Game Description:

For this prototype, we did an open-world adventure exploration game. The player has to solve puzzles to get through the fences, and to find the hidden treasure in the dungeon or to secure a trapped friend. Each layer has a different world theme and uses different mechanisms for the puzzle. We will only be doing the most inner layer and the dungeon for the time constraint. 

<br>

## Implementations and Changes from the previous prototype:

I transferred my previous escape room idea into an open-world puzzle game. The followings are the details of game settings for each layer. The game map can be imagined as an atomic structure (credit to Attack On Titan).

### Outermost layer - Dark Forest World

Elements in the scene: trees, rocks, grass, herbs, poison mushrooms

Main Element: The Ring River (Swim to pass the river)

Puzzle: Weight system (platform with weight value displayed)

-Drag and drop stones or other objects onto a platform to open the door;

-Different objects will have different weights;

-The door only opens at a specific weight number;

-The clue of the specific weight number is given somewhere else;

<br>

### Enter the fence (Door on the fence)

<br>

### Outer layer - Mathematical World

Elements in the scene: geometrical objects, streets, broken buildings 

Puzzle: Pattern system

-Arrange the pattern in the correct order;

-The correct order is hidden on the rooftop of the buildings;

-Climb up ladder/tree/building (have to be tall enough) to find the pattern clue;

-Visual cues to guide the players to climb up (huge amount of different ladders provided);

<br>

### Enter the fence (Door on the fence)

<br>

### Inner layer - Steampunk World

Elements in the scene: trees, shed, stones, crate, mechanical tools

Main Element: Blacksmith’s shop (key will be mould inside here)

Puzzle: Metal melting system

-Inventory UI with 3 interactive boxes (visual cue);

-Collect gears that are hidden in the area;

-Break the crates to collect the gear (Light one inventory box after collect);

-Push a huge stone to collect the gear ((Light two inventory box after collect);

-Climb up a tree, key in a birds nest (Last inventory box light up after collect);

-Inventory UI shines;

-Go back to the blacksmith’s shop to melt the gears into the key;

<br>

### Enter the door on the dungeon

<br>

### Enter the dungeon

-The Player’s friend was held captive in the prison room in the dungeon and the player has to save the friend.

OR

-The player is able to collect a treasure in the dungeon.

<br>

Health system: Player loses health as they explore, they can retain their health by collecting food or healing herbs.
   
On the other hand, I only succeed in adding the inventory UI for my prototype 3, but we were able to add items to the inventory in this team prototype. And we went further by giving the players a chance to merge the collected items to get a new item. 

Tiffany used the terrain and character from her prototype 3.

<br>

## Free Assets used for the environment:

-Ultimate Low Poly Dungeon by Broken Vector

https://assetstore.unity.com/packages/3d/environments/dungeons/ultimate-low-poly-dungeon-143535

<br>

-Polygon City Pack - Environment and Interior [Free] by Wand and Circles

https://assetstore.unity.com/packages/3d/polygon-city-pack-environment-and-interior-free-101685

<br>

-Medieval Voxels - Blacksmith Demo by Just Us Gamers

https://assetstore.unity.com/packages/3d/props/medieval-voxels-blacksmith-demo-104466

<br>

-Low Poly Megapack - Lite by Terra Nova Creations

https://assetstore.unity.com/packages/3d/environments/low-poly-megapack-lite-136629

<br>

## Design questions:

**1. What are the players' expectations of an open-world exploring game?**

**2. What are the goals of an open-world exploring game?**

**3. What is the players’ first reaction when they start the game?**


<br>


## Survey questions for playtesters:

1. What is the first thing that comes into your eyes when you start the game?

2. Do you think a health system will improve the gameplay experience? 

3. What are the things you would like to see in an open-world game?

4. Which part do you enjoy more In an open-world game setting?
(Do you enjoy the exploration part more? Or the puzzle-solving part?)

5. How do you find the message panels and the inventory UI?

6. How do feel about the player’s speed and camera movements?

<br>


## Notes from playtesting:

### Environment:

Most playtesters gave positive comments for the environment assets as it sets the style of the game. However, some of them think there is too much space for the outer layer than the dungeon. And all of them are interested in go into the dungeon and explore the dungeon. 

Most playtesters mentioned going into the dungeon rather than going to the outer side of the wall, this is because we set the game to make the playtesters think that the dungeon is the main goal of this game. 

We also received suggestions that we can add our previous game prototype to this scene as another level to the game.

<br>

### Character Controls and Camera:

The character size is proportional to the environment. It is at the proper size for exploring this world.

The player's turning speed is too fast, and it's hard to control the player to collect the items. Playtesters suggested using a mouse click instead of a keypress for picking up items, or maybe an icon will pop up when the player is in the range of special item.

Both the character and the camera have clipping on the environment assets, it affects players' game experience negatively.

<br>

### Message Panels and Visual Cues:

Some playtesters did not realize the inventory UI, they only realized that when we mention that they should collect something. However, most of the playtesters are clear about the functions of inventory UI and the information given by the message panel.

Most playtesters focused on the environment and the character first, that can also be the reason why they did not see the inventory at first.

<br>

### Exploration and Puzzle-solving:

Playtesters feel the urge to collect the gear once they collect the first gear.  

Some playtesters said that they explored the environment as they look for the items. And they believe the exploration part and puzzle-solving are equally important in this game setting.

<br>

### Health System:

Playtesters feel that the health system is necessary for this game setting, as it is good to be an exploration game. If we want to have a health system, we need to give it a valid reason why we want to include that.

<br>

## Reflection on the result of playtesting:

I thought a health system will improve the game experience for an adventure exploration game as it gives the player an urge to solve the puzzles to go to the next world. After playtesting, I realized that we cannot guess the player's thoughts and just put all the mechanisms we want, we need to consider the validity of the function from an overall perspective and ask for feedback from playtesters.

For this prototype, we spent too much time on figuring out the character's movement. As a result, we could not do the designed interactions with the gear(break the crates, push the stone, and climb up the tree). We will have a better time plan and task plan for the next game prototype. I also learned that we need to move on and try something new is it's not working.

We did not have all the assets set up in this prototype because the strengths of our laptops' renderer and graphic card are not strong enough. We will be adding in more environmental assets if we are choosing this idea for our final game prototype. 

We had the player start the game at the blacksmith's shop, so we thought they will have a better idea of where the fire is. However, some of the playtesters feel it might be too easy for them to find the fire as they already know where the fire is.

The character's turning speed was set too high, playtesters had problems controlling the character and pick the items. We will be reducing the turning speed and adjusting the size of the gears' box colliders. We will also be fixing the character clipping by using the navigation mesh function. 

<br>