
## Contents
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
