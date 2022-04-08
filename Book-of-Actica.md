
## Index
- [The Game](#the-game)
    - [The Map](#the-map)
        - [Visibility](#visibility)
    - [Game Objects](#game-objects)
        - [Scout Towers](#scout-towers)
        - [Resource Nodes](#resource-nodes)
    - [Game Tick Payload](#game-tick-payload)
        - [World](#world)
        - [Nodes](#nodes)
        - [Bots](#bots)
    - [The Commands](#the-commands)
        - [All Commands](#all-commands)
        - [Command Structure](#command-structure)
        - [Command: SCOUT](#command-scout)
        - [Command: MINE](#command-mine)
        - [Command: FARM](#command-farm)
        - [Command: LUMBER](#command-lumber)
        - [Command: START_CAMPFIRE](#command-startcampfire)
    - [Inter tick calculations](#inter-tick-calculations)
      - [Travel time](#travel-time)
      - [population tiers](#population-tiers)
      -[Population Growth/Decline Rate](#population-growthdecline-rate) 
    - [Endgame](#endgame)
    - [Scoring](#scoring)
    - [The Math](#the-math)
        - [Resource Distribution](#resource-distribution)
        - [Distance Calculation](#distance-calculation)
        - [Rounding](#rounding)

---
## The Map

The Map is a **square** grid of variable size. Each cell in the grid is referred to as a **node**. The map is split into a number of regions.
the map size is dependent on the number of regions.

The map contains the following objects:

* Player bases 🛖  yourself and the other opponents located in the map.
* Scout towers 🏯 points on the map that reveal other nodes around them
* Resource nodes 🟩 nodes that have harvestable resources
    * wood 🪵
    * crops 🌾🌾
    * stone 🪨

### Visibility

You will have limited visibility depending of the amount of scout towers you have visited.

At the start of the game you will only have access to your base information and all the scout towers in the map, as shown in the image below.

Once you visit a scout tower, you will have access to the resource nodes surrounding the scout tower.

![starting state](images\fig1.svg)

***

## Game Objects

Resource nodes are distributed randomly throughout the regions. The random value is within a given range.

The maximum amount of units that can enter a node, the **reward/harvest** amount and **work time** values are also determined by a random value selected within a given range. eg. 👇

```
      "QuantityRangePerRegion": [
        3,
        10
      ],
```
👆 The quantity of each node in the region is randomly selected between 3 and 10

The random values are controlled by a seed

### Player Bases

A player base is the village that the bot will be managing. It will be placed at a designated location that a player will have for the whole match.
There are four specific positions that a base could be at. These are assigned randomly to the bots in a match.
The player base is where the resources are gathered and where the units reside.

### Scout Towers
Scout towers are the main driver of resource discovery. Each region on the map has a scout tower that holds all the resource node information for that specific region.
They provide visibility of their region by disclosing the locations of resource nodes and, in the future, rival bases for the bots to make use of.

By scouting a specific tower, the bot retrieves the information from the scout tower and can now begin to harvest resources from the discovered nodes. A tower only needs to be scouted once to retrieve the region information.

The image below illustrates the regions and their scout towers, for a map with 4 regions:

![scout tower regions](images\scout-tower-regions.svg)

Each scout tower is generated and placed randomly within their respective region.

At the beginning of the game you will only have access to the scout towers as seen in the **[starting-state](#starting-state)**

Use the **[scout](#command-scout)** command to visit a scout tower to retrieve the information of the regions.

_Note: Bases who do not scout at that scout location will not have access to the area's nodes_

### Resource Nodes

These are locations where the player's units can harvest resources.

Resource nodes have a **maximum unit capacity** i.e they do not allow more units past a certain point.

Units from different bases can harvest resources on the same node. The distribution of resources is dependent on the  **number of units** for each base.

Bots have access to how many units are currently available on a node, as well as the remaining resources on that node.

_See **[Resource Distribution](#resource-distribution)** to see how resources are distributed._

There is a **finite amount** of resources that can be collected for certain resource nodes, namely: **stone** and **wood**. These resources will not replenish.

**Farming nodes** Will replenish after a certain amount ot ticks _see
**[Regeneration Rate](#regeneration-rate)**_

There are currently **three** kinds of resources:
- Food
- Wood
- Stone

_for how these resources are used see **[Resources](#resources)**_

After using the **[scout](#command-scout)** command to increase visibility there will be three resource node types available to extract resources from

- Farm
- Mine
- Forest

#### Farm

Infinite resource supply. Use the **[farm](#command-farm)** command on your units to **collect food** at this node.


#### Mine

Limited resource supply. Use the **[mine](#command-mine)** command on your units to **mine stone** at this node.

#### Forest

Limited resource supply. Use the **[lumber](#command-lumber)** command on your units to **chop wood** at this node

### Day night cycle

At the end of **10 ticks** all bots enter the night cycle of the game. This is where
