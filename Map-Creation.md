
#### Grid System - 5x5 Map
|       |       |       |       |       |
| :---: | :---: | :---: | :---: | :---: |
|  0,4  |  1,4  |  2,4  |  3,4  |  4,4  |
|  0,3  |  1,3  |  2,3  |  3,3  |  4,3  |
|  0,2  |  1,2  |  2,2  |  3,2  |  4,2  |
|  0,1  |  1,1  |  2,1  |  3,1  |  4,1  |
|  0,0  |  1,0  |  2,0  |  3,0  |  4,0  |

Grids start at 0 to use ensure the coordinate system matches with list indices. In the 5x5 Grid above, coordinates start at 0,0 (Bottom Row Column 1) and Go to 4,4 (Top Row Column 5)

### Map Layout

|  |  |  |  |  |
| :--: | :--: | :--: | :--: | :--: |
| forest | NONE | forest | **endTile** | footHills |
| forest | forest | forest | forestPath | footHills |
| NONE | forestClearing | forrtPath | forestPath | forest |
| NONE | forest | forest | forestPath | forrst |
| **startTile** | cliffPath | cliffPath | cliffPath | outCropping |

Above is a simple 5x5 game map. If the goal of the game is to move East from the *startTile* along the *cliffPath* then north along the *forrestPath* to the *endTile* then the player inputs would be: 
```
> Go East
> Go East
> Go East
> Go North
> Go North
> Go North
> Go North
```
**Player Path From Above Commands**
|      |      |      |      |      |
| :--: | :--: | :--: | :--: | :--: |
| forrest | NONE | forrest | **endTile** | footHills |
| forrest | forrest | forrest | **forrestPath** | footHills |
| NONE | forrestClearing | forrestPath | **forrestPath** | forrest |
| NONE | forrest | forrest | **forrestPath** | forrest |
| **startTile** | **cliffPath** | **cliffPath** | **cliffPath** | outCropping |

Tiles marked as NONE are empty and the player would not be allowed to go there. If a player were to give a command that would take them into a NONE tile, the player would remain in the current tile and would recieve an error message telling them they can not go that way. The same would happen if a player were to enter a command to move to a tile that is "outside" of the defined map.

### Tile Inventory
Iventories in TAGE are always able to be interacted with by the player. Map Tiles will have Inventories of Items that the player could interact with (Pick Up). If the player drops an item it will be added to the Tile's inventory. 

Tiles can also have "reserve" items. These are created Items that belong to the tile, but may not be in the inventory. These would include items in the spawn lists. Until the item is actually spawned, it will not be added to the Tile's inventory.