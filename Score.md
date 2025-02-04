# 📊 Quality Measures
Cicloways' score system is strongly built upon the grid nature of the city, where each cell influences the quality measures ​​of the route that the player is tracing to get to the destination point according to the [cell content](https://github.com/babyteam-vg/Ciclovias/wiki/Systems#content). Each [task](https://github.com/babyteam-vg/Ciclovias/wiki/Progress#-tasks) has its own [safety](#-safety), [charm](#-charm) and [flow](#-flow) requirements that the player must meet when designing the bike lane route in order to complete it.

### 🔵 Safety
Represents how safe a route is for a cyclist to travel. **Every route starts as secure**, but can become unsafe depending on the conditions of the task and the route constructed by the player.
- Passing through `🟨Traffic` areas reduces safety, which occurs when crossing streets or entrances to venues.
- `🟥Dangerous` areas also reduce the level of safety as they pose a risk to cyclists.
- `🟪Stop` points will increase the amount of safety, as long as the bike lane continues along a route where said point makes sense.
- Too much `Darkness` impacts negatively the safety of the route.

### 🟢 Charm
The only quality measure that the player **cares about actively increasing**, and he will usually need to evaluate whether increasing the route's charm is worth losing a few points in [safety](#-safety) and [flow](#-flow).
- `🟩Green` areas are the most common way to increase the charm of the route.
- `🟪Repulsive` zones negatively affect the charm of the routes as they force cyclists to go through nasty places.
- An `🟦Attraction` will improve the charm of any route.

### 🔴 Flow
Unlike the other two, the route flowness is a percentage metric, since every cell counts on its calculation, and it's increase is rather passive. 
- A crowded `🟦Attraction` can disrupt the flow of a route.
- `🟪Stop` points are the main source of reduced flow, commonly placed before any intersection.
- `Darkness` will make cyclists go slower to avoid accidents.
- Flow will increase whenever the route is approaching the destination point, and will drop whenever the route deviates from the path that is bringing the cyclist closer to the destination point.

## 👾 Code
### `CellScoresCalculator`
It is responsible for calculating the [safety](#-safety), [charm](#-charm) and [flow](#-flow) values of a single cell or full length path according to the [content of the cell](https://github.com/babyteam-vg/Ciclovias/wiki/Systems#content).
- **`CalculateSafety`** and **`CalculatePathSafety`**
- **`CalculateCharm`** and **`CalculatePathCharm`**
- **`CalculateFlow`** and **`CalculatePathFlow`***

*Returns a percentage value, rather than an absolute amount.

Every cell of a route adds or reduces the `total` of the [quality measure](#-quality-measures) according to the [cells documentation](https://github.com/babyteam-vg/Ciclovias/wiki/Systems#-cells), but it's clamped so that the player does not find himself in irrecoverable situations.

# 💯 Scoring System
According to the study [Design Aspects of Scoring Systems in Game](https://www.scirp.org/journal/paperinformation?paperid=73535#f5), there are 3 main ways to express a score system in videogames:
> **Perceptibility** indicates the level of awareness players have of their scores. **Controllability** refers to the degree of control given to players over the scores they receive. Finally, the **relationship with achievement** refers to the importance of the score to the players.

### 👁️ Perceptibility
The current [task](https://github.com/babyteam-vg/Ciclovias/wiki/Progress#-tasks) in development is shown in the UI for the player to see, indicating the level of [safety](#-safety), [charm](#-charm) and [flow](#-flow) and their progress. The score visibility is crucial for the player to know  if he is **closer to complete the task** than he was before.
<details>
  <summary>🖼️ Concept Art</summary>
  
  _Upload image here..._
  
</details>

### 🕹️ Controllability
The current value of a [quality measure](#-quality-measures) on a [task](https://github.com/babyteam-vg/Ciclovias/wiki/Tasks) is only updated when a new portion of the bike lane is built by the player, receiving **instant feedback** on the consequences of taking the bike lane down the chosen path.

### 🥇 Relationship w/Achievement
Cicloways is not an optimization game, reaching the [safety](#-safety), [charm](#-charm) and [flow](#-flow) minimum values is where the grind ends for the player, with no extra reward for surpassing them. However, [tasks' flavors](https://github.com/babyteam-vg/Ciclovias/wiki/Progress#flavors) offer a way to complete tasks beyond their initial objectives.