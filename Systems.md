# ⭕ Graph
### 🔎 Pathfinding

# 🧱 Gril
### ◾ Cells
| | Buildable | 🔵 Safety | 🟢 Charm | 🔴 Flow* | Color | Alfa |
|-|-|-|-|-|-|-|
| `Sidewalk` | ✔️ | ➕ | ➖ | | `⬜ffffff` | `1.0` |
| `Stret` | | | | | `⬛000000` | `1.0` |
| `Traffic3` | ✔️ | ➖➖➖➖ | ➖ | | `🟧ffa500` | `1.0` |
| `Traffic2` | ✔️ | ➖➖➖ | ➖ | | `🟨ffff00` | `1.0` |
| `Traffic1` | ✔️ | ➖➖ | ➖ | | `🟩00ffff` | `1.0` |
| `Dangerous` | ✔️ | ➖➖➖➖ | ➖ | | `🟥ff0000` | `1.0` |
| `Green` | ✔️ | ➕ | ➕➕ | | `🟩00ff00` | `1.0` |
| `Repulsive` | ✔️ | ➕ | ➖➖➖ | | `🟪800080` | `1.0` |
| `Attraction` | ✔️ | ➕ | ➕➕➕➕ | ➖➖ | `🟦0000ff` | `1.0` |
| `Stop`* | ✔️ | ➕➕ | ➖ | ➖➖➖ | `🟪ff007f` | `1.0` |
| `Darkness` | ✔️ | ➖ | ➖ | ➖ | | `0.5` |

*See the [flow scoring system](https://github.com/babyteam-vg/Ciclovias/wiki/Score#-flow) for a better understanding.

## 👾 Code

# 🚲 Bike Lanes
## 👾 Code
### `LaneConstructor` & `LaneDestructor`
They are sister classes, twins even, as they both manage how the player manipulates the bike lanes, either by building or destroying them.

#### Events
- **Publish**
  - **`OnLaneBuilt`:** Whenever the player adds a new node to the graph and its connections via `AddNodeAndConnections`.
  - **`OnLaneDestroyed`:** Whenever a node is disconnected from the graph and removed from the structure via `ContinueDestroying`.
  - **`OnLaneFinished`:** Whenever the player has stopped building or destroying the bike lane by releasing the corresponding mouse button via `ConfirmConstruction` or `StopDestroying`.

- **Suscriptions**
  - **`OnRightClickDown`**, **`OnRightClickHold`** and **`OnRightClickUp`**