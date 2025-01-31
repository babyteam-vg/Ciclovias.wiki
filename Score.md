# 📊 Quality Measures
Cicloways' score system is strongly built upon the grid nature of the city, where each cell influences the [quality measure](#-quality-measures) ​​of the route that the player is tracing to get to the destination point according to its cell type. Each [task](https://github.com/babyteam-vg/Ciclovias/wiki/Progress#-tasks) has its own [safety](#-safety), [charm](#-charm) and [flow](#-flow) requirements that the player must meet when designing the bike lane route in order to complete it.

## 🔵 Safety
Represents how safe a route is for a cyclist to travel. Every route starts as secure but can become unsafe depending on the conditions of the task and the route constructed by the player.
- Passing through `🟨traffic` areas reduces safety, which occurs when crossing streets or entrances to venues.
- `🟥dangerous` areas also reduce the level of safety as they pose a risk to cyclists.

## 🟢 Charm
The only quality measure that the player cares about actively increasing, and he will usually need to evaluate whether increasing the route's charm is worth losing a few points in [safety](#-safety) and [flow](#-flow).
- `🟩green` areas are the most common way to increase the charm of the route.
- `🟪repulsive` zones negatively affect the charm of the routes as they force cyclists to go through nasty places.
- An `attraction` will improve the charm of any route.

## 🔴 Flow
The route's `length` is not a direct factor influencing route flow, but naturally a long route causes cyclists to pass through more intersections.
- `🟨traffic` is the main source of reduced flow, since cyclists must look carefully at both sides before crossing.

# 💯 Scoring System
According to the study [Design Aspects of Scoring Systems in Game](https://www.scirp.org/journal/paperinformation?paperid=73535#f5), there are 3 main ways to express a score system in videogames:
> **Perceptibility** indicates the level of awareness players have of their scores. **Controllability** refers to the degree of control given to players over the scores they receive. Finally, the **relationship with achievement** refers to the importance of the score to the players.

## 👁️ Perceptibility
The current [task](https://github.com/babyteam-vg/Ciclovias/wiki/Progress#-tasks) in development is shown in the UI for the player to see, indicating the level of [safety](#-safety), [charm](#-charm) and [flow](#-flow) and their progress. The score visibility is crucial for the player to know  if he is **getting closer to complete** the task than he was before.
<details>
  <summary>🖼️ Concept Art</summary>
  
  _Upload image here..._
  
</details>

## 🕹️ Controllability
The current value of a [quality measure](#-quality-measures) on a [task](https://github.com/babyteam-vg/Ciclovias/wiki/Tasks) is only updated when a new portion of the bike lane is built by the player, receiving **instant feedback** on the consequences of taking the bike lane down the chosen path.

## 🥇 Relationship w/Achievement
Cicloways is not an optimization game, reaching the [safety](#-safety), [charm](#-charm) and [flow](#-flow) minimum values is where the grind ends for the player, with no extra reward for surpassing them. However, [tasks' flavors](https://github.com/babyteam-vg/Ciclovias/wiki/Progress#flavors) offer a way to complete tasks beyond their initial objectives.

# 👾 Code