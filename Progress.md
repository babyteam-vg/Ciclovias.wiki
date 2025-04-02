# ✅ Objectives ⚠️
### 📑 Tasks
They are the large type of missions, each one requested by a [character]() in representation of an [institution]() with a minimum level of [safety](https://github.com/babyteam-vg/Ciclovias/wiki/Score#-safety), [charm](https://github.com/babyteam-vg/Ciclovias/wiki/Score#-charm) and [flow](https://github.com/babyteam-vg/Ciclovias/wiki/Score#-flow). Generally, a task only asks the player to focus on 1 or 2 of the 3 [quality measures](https://github.com/babyteam-vg/Ciclovias/wiki/Score#-quality-measures), promoting a style that rewards designing the best route for said criterion instead of penalizing the construction of cycle paths that neglect certain sections.

#### Flavors ⚠️


### 📜 Achievements
More like a big set of small tasks that are completed naturally as the game progresses. They are not given by any character, nor ask the player to connect two specific points, but rahter demand to achieve certain long-term objectives that are partially advanced by completing [tasks](#-tasks).

## 👾 Code
### `TaskInfo`
A `ScriptableObject` that contains all the information of a task:
- The **ID** is composed by two integers: `map`, for the [`MapState`]() in which the task is unlocked and completed, and a `number`.
- The **Basic** contains the most basic information of the task: its `title`, the `character` that gives it and its `dialogs` plus some `context` for the `TaskReceiver` menu.
- In the **Requirements** there are all the minimum (or maximum) scores necessary to complete the task and its `bool` to check its relevance.
- Lastly, **Rewards** contains all the unlockable rewards, such as the `materialReward`, the ID of all the `unlockedTasks` and `rewardDialogs` from the character.

***

### `Task`
Atomic class of the tasks. Keeps track of its `state`, used material and the current score for each [quality measure](https://github.com/babyteam-vg/Ciclovias/wiki/Score#-quality-measures) calculated by [Pathfinder](). It also connects a `TaskInfo` with two [`Compound`]() (start and destination).
- **`Locked`:** Not being given by any [compound](https://github.com/babyteam-vg/Ciclovias/wiki/The-City#-compounds) yet.
- **`Unlocked`:** Unlocked as reward for completing another task.
- **`Accepted`:** Accepted in the `TaskReceiver` menu.
- **`Active`:** Started a bike line from the starting compound.
- **`Completed`:** `MeetsRequirements` and connected from start to end.
- **`Sealed`:** The task was confirmed and therefore the bike lane is now indestructible.

<details>
  <summary>Methods🫳</summary>
  
  - **`MeetsRequirements`** checks if the current material and/or [quality measure](https://github.com/babyteam-vg/Ciclovias/wiki/Score#-quality-measures) is among the requirements established in [`TaskInfo`](#taskinfo) according to its `bool`.
  
</details>

***

### `TaskManager`
This class acts as a link between individual tasks and the rest of the `Task` type classes in a transparent way, which means that it works silently updating the tasks `state` and sending signals that notify the rest of the classes about the status of said tasks.

<details>
  <summary>Variables🔡</summary>
  
  - **Dependencies**
    - **`Grid`** and **`Graph`** are necessary for the instantiation of `pathfinder` and `cellScoresCalculator`.
    - **`AudioManager`** plays the complete task and other SFX related to the tasks `state`.
    - **`GraphRenderer`**'s `currentPath` is updated so that the player can see which path is being used by `pathfinder` (temporary solution, will be replaced by splines).
    - **`Pathfinder`** and **`CellScoresCalculator`** will calculate the [safety](https://github.com/babyteam-vg/Ciclovias/wiki/Score#-safety), [charm](https://github.com/babyteam-vg/Ciclovias/wiki/Score#-charm) and [flow](https://github.com/babyteam-vg/Ciclovias/wiki/Score#-flow) scores.
  
</details>

<details>
  <summary>Events☎️</summary>
  
  - **Publish**
    - **`TaskUnlocked`**, **`TaskAccepted`**, **`TaskActivated`**, **`TaskCompleted`** and **`TaskSealed`**
  - **Subscriptions**.
    - **`MapStateAdvanced`** from `GameManager`, to seal the tasks from the previous `MapState`.
  
</details>

<details>
  <summary>Methods🫳</summary>
  
  - **`UpdateActiveTasks`** puts in and out tasks from the active list (there is no list, but changing the task `state` acts as such).
  - **`AcceptTask`** is public, so that the player can accept the task via UI.
  - **`TaskLaneStarted`** and **`TaskLaneCompleted`** check if the [`Graph`](https://github.com/babyteam-vg/Ciclovias/wiki/Systems#-graph) contains a node in one of the cells of the starting compound, or in both the starting and destination compound, respectivelly.
  - **`TaskInProgress`** checks for each task with a `state = 3` (active), chooses the fittest cell of the starting and destination compound as starting and destination nodes for the [`Pathfinder`]() A* algorythm. Then, the resulting `path` is used by [`CellScoresCalculator`](https://github.com/babyteam-vg/Ciclovias/wiki/Score#cellscorescalculator) to calculate the safety, charm and flow scores and the task is updated. Lastly, is the `MeetRequirements` method returns `True`, the task is marked as completed.
  - **`CompleteTask`** it's in charge of giving all the rewards for completing the task and notifying the compounds to search for their next giving tasks.
  - **`DecompleteTask`** 
  - **`ChangeTaskState`** changes the `state` of a task and triggers the [events](#events).
  
</details>

***

### `TaskDiary`
Singleton that contains the only task list in the entire game, **use the inspector to create new tasks**. Every task is in the list and every task-related method needs to access it if finding a tasks is needed, but only [`TaskManager`](#taskmanager) can update them, with the exception of accepting tasks.

<details>
  <summary>Variables🔡</summary>
  
  - **Dependencies**
    - **`LaneConstructor`** and **`LaneDestructor`** to subscribe to their events.
    - **[`TaskManager`](#taskmanager)** to use its methods.
  - **UI References**
    - **`contentTransform`** is just the `content` from the `ScrollView`.
    - **`acceptedTaskPrefab`** is a prefab with all the elements to display in the UI (title of the task, requirements, character, etc.).
  
</details>

<details>
  <summary>Events☎️</summary>
  
  - **Subscriptions**
    - **`OnLaneBuilt`** and **`OnLaneDestroyed`** from `LaneConstructor` and `LaneDestructor`, respectivelly. Trigger the `HandleLaneUpdated` method.
  
</details>

<details>
  <summary>Methods🫳</summary>
  
  - **`ShowAvailableTasks`** handles the instantiation of all the tasks in the task journal that the player sees in-game using the `availableTaskPrefab`.
  - **`HandleLaneUpdated`** whenever a lane is updated (built or detroyed [events](#events-1)) calls to the [`TaskManager`](#taskmanager) methods related to active tasks.
  
</details>

***

### `TaskReceiver`

***

### `CurrentTask` ⚠️
Manages the `PinnedTask`, a crucial [`Task`](#task) type variable that many methods of many classes depend to know what to display in the UI.

<details>
  <summary>Variables🔡</summary>
  
  - **Dependencies**
    - **[`TaskManager`](#taskmanager)** to subscribe to its events.
  - **UI References - Texts**
    - **`titleText`**, **`fromText`** and **`toText`**
  - **UI References - Scores**
  
</details>

<details>
  <summary>Events☎️</summary>
  
  - **Subscriptions**
    - **`OnLaneBuilt`** and **`OnLaneDestroyed`** from `LaneConstructor` and `LaneDestructor`, respectivelly. Trigger the `HandleLaneUpdated` method.
  
</details>

<details>
  <summary>Methods🫳</summary>
  
  - **`ThereIsPinned`** is a `bool`.
  - **`PinTask`** and **`UnpinTask`** update or hides the `PinnedTask` and the [`TaskWaypoint`](#taskwaypoint), respectivelly.
  - **`UpdateScoreUI`** Updates the [safety](https://github.com/babyteam-vg/Ciclovias/wiki/Score#-safety), [charm](https://github.com/babyteam-vg/Ciclovias/wiki/Score#-charm) and [flow](https://github.com/babyteam-vg/Ciclovias/wiki/Score#-flow) fill values in the UI.
  - **`UpdateTaskUI`** Updates the UI references that only change when a new task is pinned, unlike others that are constantly updated by the player actions.
  
</details>

### `TaskWaypoint`


# 🎖️ Rewards ⚠️
### 🪨 Construction Material

### 📨 Social Network

#### Illustrations

### 👤 Characters

## 👾 Code