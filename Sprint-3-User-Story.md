Here are a list of user stories that we want to complete for Sprint 3:

# Ship Hit Markers

As a user, I want to have a single visual representation of the hits on my ships so that I quickly check how well I am doing during the game.

To accomplish this, I want two boxes: one above the player's side of the game, and one above the AI's side of the game. These boxes should have the drawings of ships inside of them, with corresponding hit marks placed on them.

## Confirmation:

When the opponent hits a player's ship, the ship tracker above the board should be marked orange in the same location as the ship on the board.

When the player hits an opponents ship, the ship tracker above the board should show the exact space it was hit. These hits should correspond to the hits on the ship.

# Captains Quarters

As a player, I want a captain's quarter's square for each ship that takes two attacks to damage and will sink the ship once it is destroyed.

## Clarification

When the captain's quarters is shot the first time, it will need to take damage but still be targetable. Code will need to be modified to allow the same location to be shot twice. 

When the captain's quarters is destroyed the entire ship must be destroyed and the player needs to be informed correctly. 

## Confirmation

When the opponent shoots a player's captain's quarters, the ship will be intact. If they shoot it again the entire ship will be marked as "SUNK".

When the player shoots the opponent's captain's quarters, the location will take damage but can be shot again. If it is shot a second time it will sink the entire ship. 

# Sonar

As a player, I want to place a sonar beacon so I can find where my opponent's ships are.

## Clarification

A player can only use a sonar after they have sunk an enemy ship.

A sonar will check every square within 2 of the center (not using diagonal movement).

Squares with ships will be highlighted to show that there is something there but it hasn't been targeted yet.

## Confirmation

A player will not be able to use sonar until they have sunk an enemy ship.

It successfully marks where enemy ships are in the burst. 

It doesn't count as an attack. For example the opponent won't shoot at the player's board when a sonar is used and the place a sonar is used won't be marked as an attack. This allows the player to attack after using their sonar. 