Planes and their dungeons
# Planes
# Dungeons
## Square types
1. Obstacles
2. Spawn points
3. Interactables (Hazards, etc)
    * Movables/not
    * Trigger: art phase, chrono bomb, tactical/moving phase. 
    * Effect: damage, status, teleport, spawner (enemy), spawner (orbs).
4. Hero spawn points.

## Data file structure [DEPRECATED]
### Dungeons
Contains fields: ID, name, stagesID (list of ID), plane number, dungeon type, connections (dict with name and pair of connected stages' IDs);

Example:
``

### Stage
Contains fields: ID, squares (dict with coordinates and content), dungeonID, number of waves, is exit, is entrance, list of possible enemies, active spawn points per wave (each wave an array with the active spawn points numbers), list of interactables;

**Convention for the content of the squares dict**
* "H"-> Interactable, followed by a number that indicates the index in the list of interactables. E.g.: "H2".
* "O"-> Obstacle.
* "E"-> Enemy spawn point, may appear followed by a number that indicates the index in the list of possible enemies. No number mean random enemy. E.g.: "E" random enemy, "E3" fourth enemy in the list.
* "P"-> Hero spawn point.

**Convention for the interactables list**
An interactable will consist of a boolean indicating if it's movable, a _trigger_ value, and a pair of string and float indicating the effect. The _trigger_ value can be "-1" (meaning the interactable can be activated during tactical phase), "-2" (can be activated during art phase), or a number from 1 to infinity (indicating that it will be automatically activated after that many turns).

The effect descriptor is as follows:
* "D"-> deals damage. The float indicates how much.
* "S"-> inflicts an status. The number indicates which one (see Status).
* "T"-> Teleport. The number indicates the destination square (from left to right and up to down).
* "E"-> Enemy spawn point. The number is the index in the enemies list. Negative number means random enemy.
* "O"-> Orb, number indicates type (see Orbs).