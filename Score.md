# 📊 Quality Measures
Cicloways' score system is strongly built upon the grid nature of the city, where each cell influences the quality measures percentage ​​of the route that the player is tracing to get to the destination point according to the [cell content](https://github.com/babyteam-vg/Ciclovias/wiki/Systems#content). Each [task](https://github.com/babyteam-vg/Ciclovias/wiki/Progress#-tasks) has its own [safety](#-safety), [charm](#-charm) and [flow](#-flow) requirements that the player must meet when designing the bike lane route in order to complete it.

### 🔵 Safety
Represents how safe a route is for a cyclist to travel. Every cell adds or reduces the safety of a route, which means every lane built counts. In general, reductions are far more significant, so the decision to go through high traffic areas must be very well thought out by the player.
- Going directly into a `⬛Road` will have a catastrophic effect on the safety of the route.
- Passing through `🟧Traffic` areas reduces the safety, which occurs when crossing streets at designated intersections or entrances to venues.
- `🟨Zebra` crossings are a good are a good midpoint that allows to cross streets without reducing safety too much.
- `🟥Dangerous` areas also reduce the level of safety as they pose a risk to cyclists.
- Too much `Darkness` impacts negatively the safety of the route.

### 🟢 Charm
Unlike the [safety](#-safety), charm is only affected by a few type of cells, but there aren't many of them between the starting and the destination points, so many tasks will need to be strategically planned to pass through those places that increase the charm.
- `🟩Green` areas are the most common and cheaper way to increase the charm of the route.
- `🟪Repulsive` zones negatively affect the charm of the routes as they force cyclists to go through nasty places.
- An `🟦Attraction` will greatly enhance the charm of any route, but they are also less frequent.

### 🔴 Flow
The route flowness is a metric ever changing, not because every cell influences it, but because it is the form that the cycle lane takes that has a direct impact.
- `🟦Crossing` points are the main source of reduced flow, as they're guarded by traffic lights that force the cyclists to stop.
- Sudden changes in direction will reduce the fluidity of a cycle lane, as will the presence of uneven curves.
- A crowded `🟦Attraction` can disrupt the flow of a route.

## 👾 Code
### `CellScoresCalculator`
It is responsible for calculating the [safety](#-safety), [charm](#-charm) and [flow](#-flow) values of a single cell or full length path according to the [content of the cell](https://github.com/babyteam-vg/Ciclovias/wiki/Systems#content).

<details>
  <summary>Variables🔡</summary>
  
  - **Dependencies**
    - **`Grid`** is used to get the content of a cell and calculate its score.
    - **`Graph`** is used to get the neighbors of a node in `CalculatePathFlow`.
  
</details>

<details>
  <summary>Methods🫳</summary>
  
  - **`CalculateSafety`** and **`CalculatePathSafety`**
  - **`CalculateCharm`** and **`CalculatePathCharm`**
  - **`CalculateFlow`** and **`CalculatePathFlow`**
  
</details>

# 👷 Construction Material
Building bike lanes require construction material. Destroying (unsealed) bike lanes recovers construction material. This creates a small economy system that adds a small resources management layer to the game and allows the creation of new requirements for the tasks: a **minimum** and **maximum construction material used**.

## 👾 Code
### `MaterialManager`
Singleton that manages the consumption and addition of construction material, plus the related UI and material amount shown on screen.

<details>
  <summary>Variables🔡</summary>
  
  - **Dependencies**
    - **`InputManager`** to subscribe to events.
  - **`MaterialAmount`** stores the construction material amount in the current savefile.
  
</details>

<details>
  <summary>Events☎️</summary>
  
  - **Publish**
    - **`NotEnoughMaterial`** notifies the [`TipManager`]().
  - **Suscriptions**
    - **`OnRightClickDown`** and **`OnRightClickUp`**.
  
</details>

<details>
  <summary>Methods🫳</summary>
  
  - **`AddMaterial`** and **`ConsumeMaterial`**.
  - **`LoadMaterial`**.
  - **`ChangeToBuild`** and **`ChangeToDestroy`** switch the UI sprite when the player presses the destroy button (right-click).
  
</details>

# 💯 Scoring System
According to the study [Design Aspects of Scoring Systems in Game](https://www.scirp.org/journal/paperinformation?paperid=73535#f5), there are 3 main ways to express a score system in videogames:
> **Perceptibility** indicates the level of awareness players have of their scores. **Controllability** refers to the degree of control given to players over the scores they receive. Finally, the **relationship with achievement** refers to the importance of the score to the players.

### 👁️ Perceptibility
The current [task](https://github.com/babyteam-vg/Ciclovias/wiki/Progress#-tasks) in development is shown in the UI for the player to see, indicating the level of [safety](#-safety), [charm](#-charm) and [flow](#-flow) and its progress. The score visibility is crucial for the player to know if his actions are getting him **closer to complete the task**.
<details>
  <summary>🖼️ Concept Art</summary>
  
  _Upload image here..._
  
</details>

### 🕹️ Controllability
The current value of a [quality measure](#-quality-measures) on a [task](https://github.com/babyteam-vg/Ciclovias/wiki/Tasks) is only updated when a new portion of the bike lane is built by the player. Despite the player having all the freedom to build the bike lane wherever he likes, there's a ton of limitations that help us to design each task and the expected route that will be built, so the scores should always be around the same in every game session.

### 🥇 Relationship w/Achievement
Cicloways is not an optimization game, reaching the [safety](#-safety), [charm](#-charm) and [flow](#-flow) minimum values is where the grind ends for the player, with no extra reward for surpassing them. However, [tasks' flavors](https://github.com/babyteam-vg/Ciclovias/wiki/Progress#flavors) offer a way to complete tasks beyond their initial objectives with extra rewards.