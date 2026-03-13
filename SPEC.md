# SPEC.md — Hex Dominion

> A turn-based multiplayer strategy game with simultaneous turns, fog of war, and resource economy.
> Built on SpacetimeDB (Rust) with a Charm/Bubble Tea terminal client (Go).

---

## Table of Contents

1. [Vision](#1-vision)
2. [Game Rules](#2-game-rules)
3. [Architecture](#3-architecture)
4. [Data Schemas](#4-data-schemas)
5. [State Machine](#5-state-machine)
6. [Resolution Algorithms](#6-resolution-algorithms)
7. [Fog of War](#7-fog-of-war)
8. [Trade System](#8-trade-system)
9. [Terminal UI Specification](#9-terminal-ui-specification)
10. [SpacetimeDB Integration](#10-spacetimedb-integration)
11. [Bot AI](#11-bot-ai)
12. [Testing](#12-testing)
13. [Milestones](#13-milestones)
14. [Glossary](#14-glossary)

---

## 1. Vision

### 1.1 Elevator Pitch

Hex Dominion is a 2-4 player strategic territory control game blending Risk's conquest with Catan's resource economy. Players simultaneously plan their turns, then watch orders resolve—creating tense moments of anticipation and outmaneuvering opponents through prediction rather than reaction.

### 1.2 Core Pillars

| Pillar | Description |
|--------|-------------|
| **Strategic Depth** | Simultaneous turns reward prediction and mind-games |
| **Accessible Complexity** | Simple rules, emergent strategy |
| **Terminal-Native** | Beautiful TUI experience via Charm ecosystem |
| **Real-Time Multiplayer** | SpacetimeDB handles sync, no custom netcode |

### 1.3 Target Experience
"I thought he'd push north, so I fortified there—but he went east and took my gold hex. Next turn, I'll feint south and actually swing my cavalry around through the fog..."

### 1.4 Platform & Constraints - **Server**: Headless Linux VM - **Client**: Terminal (SSH-accessible, no GUI required) - **Players**: 2-4 humans or bots - **Game Length**: 20-40 minutes - **Turn Time**: 60 seconds planning phase --- ## 2. Game Rules ### 2.1 Map #### 2.1.1 Hex Grid The map is a hexagonal grid using axial coordinates (q, r):
╱‾‾‾╲ ╱‾‾‾╲ ╱‾‾‾╲ ╱ 0,0 ╲ ╱ 1,0 ╲ ╱ 2,0 ╲ ╲ ╱ ╲ ╱ ╲ ╱ ╱‾‾‾╲‾‾‾╱‾‾‾╲‾‾‾╱‾‾‾╲‾‾‾╱‾‾‾╲

╱ 0,1 ╲ ╱ 1,1 ╲ ╱ 2,1 ╲ ╱ 3,1 ╲ ╲ ╱ ╲ ╱ ╲ ╱ ╲ ╱ ╲‾‾‾╱‾‾‾╲‾‾‾╱‾‾‾╲‾‾‾╱‾‾‾╲‾‾‾╱ ╱ 0,2 ╲ ╱ 1,2 ╲ ╱ 2,2 ╲ ╲ ╱ ╲ ╱ ╲ ╱ ╲‾‾‾╱ ╲‾‾‾╱ ╲‾‾‾╱

**Coordinate System**: Axial (q, r) where: - q increases east - r increases southeast - Six neighbors: (q±1, r), (q, r±1), (q+1, r-1), (q-1, r+1) #### 2.1.2 Map Sizes | Size | Total Hexes | Recommended Players | |------|-------------|---------------------| | Small | 37 | 2 | | Medium | 61 | 2-3 | | Large | 91 | 3-4 | #### 2.1.3 Terrain Types | Terrain | Symbol | Resource | Movement Cost | Defense Bonus | Blocks LoS | |---------|--------|----------|---------------|---------------|------------| | Plains | `🌾` | Food (not implemented v1) | 1 | 0 | No | | Forest | `🌲` | Wood | 2 | +1 | No | | Mountain | `⛰️` | Stone | 3 | +2 | Yes | | Mine | `⛏️` | Iron | 1 | 0 | No | | Market | `💰` | Gold | 1 | 0 | No | | Water | `🌊` | — | Impassable | — | No | | Wasteland | `🏜️` | — | 1 | 0 | No | ### 2.2 Resources | Resource | Symbol | Primary Source | Used For | |----------|--------|----------------|----------| | Wood | 🌲 | Forest hexes | Buildings, basic units | | Stone | �ite|Mountain hexes | Fortifications, upgrades | | Iron | ⛏️ | Mine hexes | Military units | | Gold | 💰 | Market hexes | Anything (2:1 ratio), trade | #### 2.2.1 Harvest Rates Each controlled hex with an Outpost produces resources at start of turn: | Terrain | Base Yield | |---------|------------| | Forest | 2 Wood | | Mountain | 1 Stone | | Mine | 2 Iron | | Market | 1 Gold | | Others | 0 | **Upgrades** (future): Mines and Markets can be upgraded to increase yield. ### 2.3 Buildings | Building | Cost | Build Time | Effect | Can Build On | |----------|------|------------|--------|--------------| | Outpost | 2🌲 1⛰ | Instant | Claims hex, enables harvest | Unowned hex | | Fort | 3⛰ 2⛏️ | Instant | +3 defense | Owned hex | | Barracks | 2🌲 2⛏️ | Instant | Can recruit units here | Owned hex | | Market | 3🌲 2💰 | Instant | 2:1 trade ratio (vs 3:1) | Owned hex | | Watchtower | 2⛰ 1💰 | Instant | +1 visibility range | Owned hex | **Building Limits**: - 1 building per hex (except Outpost which is required) - Cannot build on Water - Must own hex to build (except Outpost which claims) ### 2.4 Units | Unit | Cost | Strength | Speed | Vision | Special | |------|------|----------|-------|--------|---------| | Militia | 1🌲 1⛏️ | 1 | 1 | 1 | Cheap, recruits anywhere | | Soldier | 2⛏️ 1💰 | 2 | 1 | 1 | Standard infantry | | Cavalry | 2⛏️ 2💰 | 2 | 3 | 2 | Fast, scouts | | Siege | 3⛏️ 3💰 | 3 | 1 | 1 | +3 vs buildings | **Unit Rules**: - Recruited at Barracks (Militia can be recruited at any owned hex) - Max 5 units per hex (stacking limit) - Units belong to a player, not a hex - Units can only be given orders during Planning phase ### 2.5 Combat #### 2.5.1 Combat Resolution Combat is **deterministic** (no dice) but has **hidden information** (fog of war).
Attacker Strength = Σ(unit strength) + terrain_attack_bonus Defender Strength = Σ(unit strength) + building_defense + terrain_defense

If Attacker > Defender: Defender loses ceil((Attacker - Defender) / 2) units (weakest first) Attacker captures hex if all defenders eliminated

If Defender >= Attacker: Attacker loses ceil((Defender - Attacker) / 2) + 1 units Attack fails, surviving attackers retreat to origin

#### 2.5.2 Simultaneous Combat When both players attack each other's hexes in the same turn: - Both combats resolve independently - Units that left a hex are not present to defend - Creates "ships passing in the night" tactics #### 2.5.3 Siege Combat When attacking a hex with a Fort:
Fort Defense Bonus = 3 Siege Unit Bonus vs Fort = 3 (cancels out)

### 2.6 Victory Conditions Configurable at game creation: | Mode | Condition | Default | |------|-----------|---------| | Domination | Control X% of non-water hexes | 60% | | Elimination | Last player with units | — | | Economic | Accumulate X gold (banked, not spent) | 30 | | Points | First to X VP | 15 | **Victory Points (Points mode)**: - 1 VP per controlled hex - 2 VP per Fort - 3 VP for largest army - 3 VP for most territory --- ## 3. Architecture ### 3.1 System Overview
┌─────────────────────────────────────────────────────────────────────┐ │ GAME CLIENTS │ │ │ │ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │ │ │ TUI Client │ │ TUI Client │ │ Bot Client │ │ │ │ (Go/Charm) │ │ (Go/Charm) │ │ (Go) │ │ │ └──────┬──────┘ └──────┬──────┘ └──────┬──────┘ │ │ │ │ │ │ └──────────┼─────────────────┼─────────────────┼──────────────────────┘ │ │ │ │ WebSocket │ WebSocket │ WebSocket │ (SpacetimeDB │ │ │ Protocol) │ │ ▼ ▼ ▼ ┌─────────────────────────────────────────────────────────────────────┐ │ SPACETIMEDB SERVER │ │ │ │ ┌─────────────────────────────────────────────────────────────┐ │ │ │ TABLES (Persistent State) │ │ │ │ ├── games, players, hexes, units, buildings │ │ │ │ ├── orders, trades, visibility_cache │ │ │ │ └── events (audit log) │ │ │ └─────────────────────────────────────────────────────────────┘ │ │ │ │ ┌─────────────────────────────────────────────────────────────┐ │ │ │ REDUCERS (State Transitions) │ │ │ │ ├── Game: create, join, start, forfeit │ │ │ │ ├── Orders: queue_move, queue_build, queue_recruit │ │ │ │ ├── Trade: propose, counter, accept, reject │ │ │ │ ├── Turn: ready, force_resolve (timeout) │ │ │ │ └── Resolution: (scheduled) resolve_turn │ │ │ └─────────────────────────────────────────────────────────────┘ │ │ │ │ ┌─────────────────────────────────────────────────────────────┐ │ │ │ SUBSCRIPTIONS (Real-time Sync) │ │ │ │ └── Filtered by player: only visible hexes/units │ │ │ └─────────────────────────────────────────────────────────────┘ │ │ │ └─────────────────────────────────────────────────────────────────────┘

### 3.2 Technology Stack | Component | Technology | Version | Purpose | |-----------|------------|---------|---------| | Server Runtime | SpacetimeDB | latest | Database + compute | | Server Language | Rust | 1.75+ | Game logic | | Client Framework | Bubble Tea | v0.25+ | TUI application | | Client Styling | Lip Gloss | v0.10+ | Terminal styling | | Client Components | Bubbles | v0.18+ | Reusable widgets | | Client Animations | Harmonica | v0.2+ | Smooth transitions | | Client Language | Go | 1.22+ | Client implementation | | Protocol | SpacetimeDB SDK | (Go) | Client-server sync | ### 3.3 Directory Structure
hex-dominion/ ├── server/ # Rust + SpacetimeDB │ ├── Cargo.toml │ ├── src/ │ │ ├── lib.rs # Module entry, table definitions │ │ ├── schema/ │ │ │ ├── mod.rs │ │ │ ├── game.rs # Game, GameSettings │ │ │ ├── player.rs # Player, Resources │ │ │ ├── map.rs # Hex, Terrain, Building │ │ │ ├── unit.rs # Unit, UnitType │ │ │ ├── order.rs # Order, OrderType │ │ │ └── trade.rs # Trade, TradeStatus │ │ ├── reducers/ │ │ │ ├── mod.rs │ │ │ ├── game.rs # create_game, join_game, start_game │ │ │ ├── orders.rs # queue_, cancel_order │ │ │ ├── turn.rs # player_ready, resolve_turn │ │ │ └── trade.rs # propose, counter, accept, reject │ │ ├── logic/ │ │ │ ├── mod.rs │ │ │ ├── combat.rs # Combat resolution │ │ │ ├── movement.rs # Movement validation, pathfinding │ │ │ ├── visibility.rs # Fog of war calculations │ │ │ ├── economy.rs # Resource harvesting, costs │ │ │ └── victory.rs # Win condition checks │ │ └── mapgen/ │ │ ├── mod.rs │ │ └── generator.rs # Procedural map generation │ └── tests/ │ ├── combat_tests.rs │ ├── movement_tests.rs │ └── integration_tests.rs │ ├── client/ # Go + Bubble Tea │ ├── go.mod │ ├── go.sum │ ├── main.go # Entry point │ ├── app/ │ │ ├── app.go # Root Bubble Tea model │ │ ├── screens/ │ │ │ ├── menu.go # Main menu │ │ │ ├── lobby.go # Game lobby │ │ │ ├── game.go # Main game screen │ │ │ └── postgame.go # Results screen │ │ └── components/ │ │ ├── hexmap.go # Hex grid renderer │ │ ├── sidebar.go # Resources, unit list │ │ ├── commandbar.go # Input area │ │ ├── orderqueue.go # Queued orders display │ │ ├── tradepanel.go # Trade UI │ │ ├── minimap.go # Overview map │ │ └── phasebanner.go # Current phase display │ ├── model/ │ │ ├── game.go # Local game state │ │ ├── hex.go # Hex, Coord types │ │ ├── unit.go # Unit types │ │ ├── order.go # Order queue │ │ ├── fog.go # Visibility state │ │ └── player.go # Player info │ ├── network/ │ │ ├── client.go # SpacetimeDB client wrapper │ │ ├── subscriptions.go # Table subscriptions │ │ └── reducers.go # Reducer call wrappers │ ├── render/ │ │ ├── hex.go # Hex ASCII rendering │ │ ├── styles.go # Lip Gloss style definitions │ │ ├── colors.go # Color palette │ │ └── animation.go # Harmonica animations │ └── input/ │ ├── keybindings.go # Key mapping │ └── commands.go # Command parser │ ├── bot/ # AI player (Go) │ ├── go.mod │ ├── main.go │ ├── ai/ │ │ ├── evaluator.go # Board evaluation │ │ ├── strategies/ │ │ │ ├── aggressive.go │ │ │ ├── defensive.go │ │ │ └── economic.go │ │ └── planner.go # Order generation │ └── runner/ │ └── headless.go # Headless game runner │ ├── docs/ │ ├── RULES.md # Player-facing rules │ ├── ARCHITECTURE.md # Technical deep-dive │ ├── SETUP.md # Installation guide │ └── CONTRIBUTING.md │ ├── scripts/ │ ├── dev.sh # Start local dev environment │ ├── test.sh # Run all tests │ └── simulate.sh # Run bot vs bot games │ ├── .github/ │ └── workflows/ │ ├── ci.yml # Build + test │ └── release.yml # Binary releases │ ├── SPEC.md # This file ├── README.md └── LICENSE_

--- ## 4. Data Schemas ### 4.1 Server Schemas (Rust/SpacetimeDB) ```rust // ============================================================ // schema/game.rs // ============================================================ use spacetimedb::{spacetimedb, Identity, Timestamp}; #[spacetimedb(table)] pub struct Game { #[primarykey] pub id: u64, pub phase: GamePhase, pub turn: u32, pub turn_deadline: Timestamp, pub settings: GameSettings, pub winner: Option<Identity>, pub created_at: Timestamp, } #[derive(Clone, Debug, PartialEq, SpacetimeType)] pub enum GamePhase { Lobby, // Waiting for players Planning, // Players queue orders Resolving, // Server processing (brief) Reveal, // Showing results Ended, // Game over } #[derive(Clone, Debug, SpacetimeType)] pub struct GameSettings { pub map_size: MapSize, pub max_players: u8, pub turn_time_secs: u32, pub victory_mode: VictoryMode, pub victory_threshold: u32, pub fog_of_war: bool, } #[derive(Clone, Debug, SpacetimeType)] pub enum MapSize { Small, Medium, Large } #[derive(Clone, Debug, SpacetimeType)] pub enum VictoryMode { Domination, Elimination, Economic, Points } // ============================================================ // schema/player.rs // ============================================================ #[spacetimedb(table)] pub struct Player { #[primarykey] pub id: u64, pub game_id: u64, pub identity: Identity, // SpacetimeDB identity pub name: String, pub color: PlayerColor, pub resources: Resources, pub is_ready: bool, // Ready for turn resolution pub is_eliminated: bool, pub connected: bool, } #[derive(Clone, Debug, Default, SpacetimeType)] pub struct Resources { pub wood: i32, pub stone: i32, pub iron: i32, pub gold: i32, } #[derive(Clone, Debug, SpacetimeType)] pub enum PlayerColor { Red, Blue, Green, Yellow } // ============================================================ // schema/map.rs // ============================================================ #[spacetimedb(table)] pub struct Hex { #[primarykey] pub id: u64, pub game_id: u64, pub q: i32, // Axial coordinate pub r: i32, // Axial coordinate pub terrain: Terrain, pub owner: Option<u64>, // Player ID pub building: Option<Building>, } #[derive(Clone, Debug, SpacetimeType)] pub enum Terrain { Plains, Forest, Mountain, Mine, Market, Water, Wasteland, } #[derive(Clone, Debug, SpacetimeType)] pub struct Building { pub building_type: BuildingType, pub health: u32, // For siege damage (future) } #[derive(Clone, Debug, SpacetimeType)] pub enum BuildingType { Outpost, Fort, Barracks, Market, Watchtower, } // ============================================================ // schema/unit.rs // ============================================================ #[spacetimedb(table)] pub struct Unit { #[primarykey] pub id: u64, pub game_id: u64, pub owner: u64, // Player ID pub hex_id: u64, // Current position pub unit_type: UnitType, } #[derive(Clone, Debug, SpacetimeType)] pub enum UnitType { Militia, Soldier, Cavalry, Siege, } impl UnitType { pub fn strength(&self) -> u32 { match self { UnitType::Militia => 1, UnitType::Soldier => 2, UnitType::Cavalry => 2, UnitType::Siege => 3, } } pub fn speed(&self) -> u32 { match self { UnitType::Cavalry => 3, _ => 1, } } pub fn vision(&self) -> u32 { match self { UnitType::Cavalry => 2, _ => 1, } } } // ============================================================ // schema/order.rs // ============================================================ #[spacetimedb(table)] pub struct Order { #[primarykey] pub id: u64, pub game_id: u64, pub player_id: u64, pub turn: u32, pub order_type: OrderType, pub status: OrderStatus, } #[derive(Clone, Debug, SpacetimeType)] pub enum OrderType { Move { unit_ids: Vec<u64>, target_hex: u64, }, Build { hex_id: u64, building_type: BuildingType, }, Recruit { hex_id: u64, unit_type: UnitType, }, } #[derive(Clone, Debug, SpacetimeType)] pub enum OrderStatus { Pending, // Queued, not yet resolved Executed, // Successfully completed Failed, // Could not execute (invalid) Cancelled, // Player cancelled } // ============================================================ // schema/trade.rs // ============================================================ #[spacetimedb(table)] pub struct Trade { #[primarykey] pub id: u64, pub game_id: u64, pub from_player: u64, pub to_player: Option<u64>, // None = broadcast offer pub offer: Resources, pub request: Resources, pub status: TradeStatus, pub turn_created: u32, pub message: Option<String>, } #[derive(Clone, Debug, SpacetimeType)] pub enum TradeStatus { Pending, Accepted, Rejected, Countered, // New trade created as counter Expired, // Turn ended without resolution Executed, // Resources exchanged } // ============================================================ // schema/visibility.rs (derived, not stored) // ============================================================ // Visibility is computed, not stored. But we cache for performance. #[spacetimedb(table)] pub struct VisibilityCache { #[primarykey] pub id: u64, pub game_id: u64, pub player_id: u64, pub hex_id: u64, pub state: VisibilityState, pub last_seen_turn: u32, pub last_seen_data: Option<HexSnapshot>, } #[derive(Clone, Debug, SpacetimeType)] pub enum VisibilityState { Visible, // Currently visible Remembered, // Was visible, now in fog Unknown, // Never seen } #[derive(Clone, Debug, SpacetimeType)] pub struct HexSnapshot { pub owner: Option<u64>, pub building: Option<BuildingType>, pub unit_count: u32, // Approximate, not exact } // ============================================================ // schema/event.rs (audit log) // ============================================================ #[spacetimedb(table)] pub struct GameEvent { #[primarykey] pub id: u64, pub game_id: u64, pub turn: u32, pub event_type: EventType, pub data: String, // JSON payload pub timestamp: Timestamp, } #[derive(Clone, Debug, SpacetimeType)] pub enum EventType { GameCreated, PlayerJoined, GameStarted, TurnResolved, Combat, BuildingConstructed, UnitRecruited, TradeExecuted, PlayerEliminated, GameEnded, }
4.2 Client Schemas (Go)
// ============================================================
// model/game.go
// ============================================================

package model

import "time"

type Game struct {
    ID           uint64
    Phase        GamePhase
    Turn         uint32
    TurnDeadline time.Time
    Settings     GameSettings
    Winner       *uint64
}

type GamePhase string

const (
    PhaseLobby    GamePhase = "lobby"
    PhasePlanning GamePhase = "planning"
    PhaseResolving GamePhase = "resolving"
    PhaseReveal   GamePhase = "reveal"
    PhaseEnded    GamePhase = "ended"
)

type GameSettings struct {
    MapSize          string `json:"map_size"`
    MaxPlayers       uint8  `json:"max_players"`
    TurnTimeSecs     uint32 `json:"turn_time_secs"`
    VictoryMode      string `json:"victory_mode"`
    VictoryThreshold uint32 `json:"victory_threshold"`
    FogOfWar         bool   `json:"fog_of_war"`
}

// ============================================================
// model/hex.go
// ============================================================

type Coord struct {
    Q int32
    R int32
}

// Axial coordinate neighbors
func (c Coord) Neighbors() []Coord {
    return []Coord{
        {c.Q + 1, c.R},
        {c.Q - 1, c.R},
        {c.Q, c.R + 1},
        {c.Q, c.R - 1},
        {c.Q + 1, c.R - 1},
        {c.Q - 1, c.R + 1},
    }
}

func (c Coord) Distance(other Coord) int {
    return (abs(c.Q-other.Q) + abs(c.Q+c.R-other.Q-other.R) + abs(c.R-other.R)) / 2
}

type Hex struct {
    ID       uint64
    Coord    Coord
    Terrain  Terrain
    Owner    *uint64
    Building *Building
}

type Terrain string

const (
    TerrainPlains    Terrain = "plains"
    TerrainForest    Terrain = "forest"
    TerrainMountain  Terrain = "mountain"
    TerrainMine      Terrain = "mine"
    TerrainMarket    Terrain = "market"
    TerrainWater     Terrain = "water"
    TerrainWasteland Terrain = "wasteland"
)

func (t Terrain) Symbol() string {
    switch t {
    case TerrainPlains:    return "🌾"
    case TerrainForest:    return "🌲"
    case TerrainMountain:  return "⛰️"
    case TerrainMine:      return "⛏️"
    case TerrainMarket:    return "💰"
    case TerrainWater:     return "🌊"
    case TerrainWasteland: return "🏜️"
    default:               return "?"
    }
}

func (t Terrain) MovementCost() int {
    switch t {
    case TerrainForest:   return 2
    case TerrainMountain: return 3
    case TerrainWater:    return -1 // Impassable
    default:              return 1
    }
}

type Building struct {
    Type   BuildingType
    Health uint32
}

type BuildingType string

const (
    BuildingOutpost    BuildingType = "outpost"
    BuildingFort       BuildingType = "fort"
    BuildingBarracks   BuildingType = "barracks"
    BuildingMarket     BuildingType = "market"
    BuildingWatchtower BuildingType = "watchtower"
)

// ============================================================
// model/unit.go
// ============================================================

type Unit struct {
    ID       uint64
    Owner    uint64
    HexID    uint64
    UnitType UnitType
}

type UnitType string

const (
    UnitMilitia UnitType = "militia"
    UnitSoldier UnitType = "soldier"
    UnitCavalry UnitType = "cavalry"
    UnitSiege   UnitType = "siege"
)

func (u UnitType) Strength() int {
    switch u {
    case UnitMilitia: return 1
    case UnitSoldier: return 2
    case UnitCavalry: return 2
    case UnitSiege:   return 3
    default:          return 0
    }
}

func (u UnitType) Speed() int {
    switch u {
    case UnitCavalry: return 3
    default:          return 1
    }
}

func (u UnitType) Symbol() string {
    switch u {
    case UnitMilitia: return "♟"
    case UnitSoldier: return "♞"
    case UnitCavalry: return "♘"
    case UnitSiege:   return "♜"
    default:          return "?"
    }
}

// ============================================================
// model/order.go
// ============================================================

type Order struct {
    ID        uint64
    Type      OrderType
    Status    OrderStatus
    // Type-specific fields
    UnitIDs   []uint64   // For Move
    TargetHex uint64     // For Move, Build
    BuildType BuildingType // For Build
    UnitType  UnitType   // For Recruit
}

type OrderType string

const (
    OrderMove    OrderType = "move"
    OrderBuild   OrderType = "build"
    OrderRecruit OrderType = "recruit"
)

type OrderStatus string

const (
    OrderPending   OrderStatus = "pending"
    OrderExecuted  OrderStatus = "executed"
    OrderFailed    OrderStatus = "failed"
    OrderCancelled OrderStatus = "cancelled"
)

// ============================================================
// model/player.go
// ============================================================

type Player struct {
    ID          uint64
    Name        string
    Color       PlayerColor
    Resources   Resources
    IsReady     bool
    IsEliminated bool
    Connected   bool
}

type PlayerColor string

const (
    ColorRed    PlayerColor = "red"
    ColorBlue   PlayerColor = "blue"
    ColorGreen  PlayerColor = "green"
    ColorYellow PlayerColor = "yellow"
)

func (c PlayerColor) ANSI() string {
    switch c {
    case ColorRed:    return "#FF6B6B"
    case ColorBlue:   return "#4ECDC4"
    case ColorGreen:  return "#2ECC71"
    case ColorYellow: return "#F1C40F"
    default:          return "#FFFFFF"
    }
}

type Resources struct {
    Wood  int32
    Stone int32
    Iron  int32
    Gold  int32
}

func (r Resources) CanAfford(cost Resources) bool {
    return r.Wood >= cost.Wood &&
           r.Stone >= cost.Stone &&
           r.Iron >= cost.Iron &&
           r.Gold >= cost.Gold
}

func (r *Resources) Subtract(cost Resources) {
    r.Wood -= cost.Wood
    r.Stone -= cost.Stone
    r.Iron -= cost.Iron
    r.Gold -= cost.Gold
}

// ============================================================
// model/fog.go
// ============================================================

type VisibilityState string

const (
    VisibilityVisible    VisibilityState = "visible"
    VisibilityRemembered VisibilityState = "remembered"
    VisibilityUnknown    VisibilityState = "unknown"
)

type FogState struct {
    HexVisibility map[uint64]VisibilityState
    LastSeen      map[uint64]HexSnapshot
}

type HexSnapshot struct {
    Owner     *uint64
    Building  *BuildingType
    UnitCount int
    SeenTurn  uint32
}

// ============================================================
// model/trade.go
// ============================================================

type Trade struct {
    ID        uint64
    From      uint64
    To        *uint64  // nil = broadcast
    Offer     Resources
    Request   Resources
    Status    TradeStatus
    Message   string
}

type TradeStatus string

const (
    TradePending   TradeStatus = "pending"
    TradeAccepted  TradeStatus = "accepted"
    TradeRejected  TradeStatus = "rejected"
    TradeCountered TradeStatus = "countered"
    TradeExpired   TradeStatus = "expired"
    TradeExecuted  TradeStatus = "executed"
)
5. State Machine
5.1 Game Lifecycle
┌──────────────────────────────────────────────────────┐ │ │ ▼ │ ┌─────────┐ ┌─────────┐ ┌──────────┐ ┌─────────┐ ┌─────────┐ │ │ LOBBY │───▶│PLANNING │───▶│RESOLVING │───▶│ REVEAL │───▶│ ENDED │ │ └─────────┘ └─────────┘ └──────────┘ └─────────┘ └─────────┘ │ │ │ │ │ │ │ │ │ │ (no winner) │ │ ▼ ▼ ▼ │ │ 60 seconds < 1 second 10 seconds │ │ or all ready then loop ───────────────────── │ │ Conditions: │ - min 2 players │ - host clicks start │ ▼
5.2 Phase Details
LOBBY
Players can join/leave
Host configures settings
Transition: Host calls start_game() with 2+ players
PLANNING (60 seconds default)
Players queue orders (Move, Build, Recruit)
Players negotiate trades
Players mark ready (optional, speeds up phase)
Transition: Timer expires OR all players ready
RESOLVING (< 1 second)
Server processes all orders simultaneously
Order: Harvest → Builds → Recruits → Moves → Combat → Trades
Update visibility cache
Check victory conditions
Transition: Always to REVEAL (or ENDED if winner)
REVEAL (10 seconds)
Clients animate results
Combat outcomes displayed
Trade completions shown
Transition: Timer expires → PLANNING (next turn)
ENDED
Display final standings
Option to rematch
Terminal state
5.3 Resolution Order
Within RESOLVING phase, strict order:

1. HARVEST - Each owned hex with Outpost generates resources - Add to player's stockpile 2. BUILDS - Process all build orders simultaneously - Deduct costs (already validated when queued) - Place buildings 3. RECRUITS - Process all recruit orders simultaneously - Deduct costs - Spawn units at hex 4. MOVES - All units move simultaneously - Multiple units to same hex = combat (resolved in step 5) 5. COMBAT - For each hex with opposing units: - Calculate strengths - Determine casualties - Update unit counts - Update hex ownership if applicable 6. TRADES - Execute all accepted trades - Mark pending trades as expired 7. VICTORY CHECK - Evaluate victory conditions - If met: transition to ENDED - Else: transition to REVEAL
6. Resolution Algorithms
6.1 Combat Resolution
/// Resolve combat at a single hex
fn resolve_combat(hex: &Hex, attackers: Vec<&Unit>, defenders: Vec<&Unit>) -> CombatResult {
    let attacker_strength: u32 = attackers.iter()
        .map(|u| u.unit_type.strength())
        .sum();
    
    let defender_strength: u32 = defenders.iter()
        .map(|u| u.unit_type.strength())
        .sum::<u32>()
        + hex.defense_bonus()
        + hex.building.map(|b| b.defense_bonus()).unwrap_or(0);
    
    if attacker_strength > defender_strength {
        let damage = (attacker_strength - defender_strength + 1) / 2;
        let casualties = select_casualties(&defenders, damage);
        
        CombatResult {
            winner: CombatWinner::Attacker,
            attacker_losses: vec![],
            defender_losses: casualties,
            hex_captured: defenders.len() == casualties.len(),
        }
    } else {
        let damage = (defender_strength - attacker_strength) / 2 + 1;
        let casualties = select_casualties(&attackers, damage);
        
        CombatResult {
            winner: CombatWinner::Defender,
            attacker_losses: casualties,
            defender_losses: vec![],
            hex_captured: false,
        }
    }
}

/// Select which units die (weakest first)
fn select_casualties(units: &[&Unit], damage: u32) -> Vec<UnitId> {
    let mut sorted: Vec<_> = units.iter().collect();
    sorted.sort_by_key(|u| u.unit_type.strength());
    
    let mut remaining_damage = damage;
    let mut casualties = vec![];
    
    for unit in sorted {
        if remaining_damage == 0 { break; }
        casualties.push(unit.id);
        remaining_damage = remaining_damage.saturating_sub(1);
    }
    
    casualties
}
6.2 Movement Resolution
/// Resolve all movement orders for a turn
fn resolve_movement(game_id: u64, orders: Vec<Order>) -> Vec<MovementResult> {
    let mut results = vec![];
    let mut unit_destinations: HashMap<UnitId, HexId> = HashMap::new();
    let mut hex_arrivals: HashMap<HexId, Vec<UnitId>> = HashMap::new();
    
    // Phase 1: Validate and record intended moves
    for order in orders {
        if let OrderType::Move { unit_ids, target_hex } = order.order_type {
            for unit_id in unit_ids {
                let unit = Unit::find(unit_id);
                let distance = hex_distance(unit.hex_id, target_hex);
                
                if distance <= unit.unit_type.speed() {
                    unit_destinations.insert(unit_id, target_hex);
                    hex_arrivals.entry(target_hex).or_default().push(unit_id);
                } else {
                    results.push(MovementResult::Failed { 
                        unit_id, 
                        reason: "Destination too far".into() 
                    });
                }
            }
        }
    }
    
    // Phase 2: Execute moves (combat handled separately)
    for (unit_id, target_hex) in unit_destinations {
        Unit::update_position(unit_id, target_hex);
        results.push(MovementResult::Success { unit_id, target_hex });
    }
    
    results
}
6.3 Visibility Calculation
/// Calculate all visible hexes for a player
fn calculate_visibility(game_id: u64, player_id: u64) -> HashSet<HexId> {
    let mut visible = HashSet::new();
    
    // From owned buildings
    for hex in Hex::filter_by_owner(game_id, player_id) {
        let range = match &hex.building {
            Some(b) if b.building_type == BuildingType::Watchtower => 2,
            Some(b) if b.building_type == BuildingType::Fort => 2,
            _ => 1,
        };
        
        for neighbor in hex_neighbors_within(hex.coord, range) {
            if !blocks_line_of_sight(hex.coord, neighbor) {
                visible.insert(neighbor);
            }
        }
    }
    
    // From units
    for unit in Unit::filter_by_owner(game_id, player_id) {
        let range = unit.unit_type.vision();
        let hex = Hex::find(unit.hex_id);
        
        for neighbor in hex_neighbors_within(hex.coord, range) {
            if !blocks_line_of_sight(hex.coord, neighbor) {
                visible.insert(neighbor);
            }
        }
    }
    
    visible
}

/// Check if terrain blocks line of sight
fn blocks_line_of_sight(from: Coord, to: Coord) -> bool {
    for coord in line_between(from, to) {
        let hex = Hex::find_by_coord(coord);
        if hex.terrain == Terrain::Mountain && coord != from && coord != to {
            return true;
        }
    }
    false
}
7. Fog of War
7.1 Visibility Rules
Source	Range	Notes
Outpost	1 hex	Standard building
Fort	2 hexes	Elevated position
Watchtower	2 hexes	Dedicated scouting
Unit (standard)	1 hex	Infantry, siege
Cavalry	2 hexes	Scout role
7.2 Line of Sight
Mountains block visibility:

[You] ──────▶ [Mountain] ──────▶ [Hidden] ⛰️ (blocks LoS)
7.3 Memory System
When a hex leaves visibility:

State changes to Remembered
Snapshot saved: owner, building type, approximate unit count
Display shows grayed-out last-known state
Question mark indicates uncertainty: [R?]
7.4 Server-Side Filtering
SpacetimeDB subscriptions filter data:

#[spacetimedb::reducer]
pub fn subscribe_game_state(ctx: &ReducerContext, game_id: u64) {
    let player_id = get_player_id(ctx.sender);
    let visible_hexes = calculate_visibility(game_id, player_id);
    
    // Client only receives:
    // - Own player data (full)
    // - Other players (name, color, not resources)
    // - Hexes in visible_hexes (full data)
    // - Units on visible hexes (full data)
    // - Remembered hex snapshots (stale data)
}
7.5 Client Display States
func (h HexView) Render(vis VisibilityState, snapshot *HexSnapshot) string {
    style := styles.Visible
    content := h.FullContent()
    
    switch vis {
    case VisibilityRemembered:
        style = styles.Remembered // Dimmed, italic
        content = snapshot.Content() + "?"
    case VisibilityUnknown:
        style = styles.Unknown // Very dim
        content = "???"
    }
    
    return style.Render(content)
}
8. Trade System
8.1 Trade Modes
Simple Mode (Quick Swap)
Immediate resource exchange
No negotiation
3:1 default ratio, 2:1 with Market building
Complex Mode (Negotiation)
Multi-turn offers and counteroffers
Binding agreements that execute at resolution
Free-form messages
8.2 Trade Flow
┌─────────────────────────────────────────────────────────────────────┐ │ TRADE STATE MACHINE │ ├─────────────────────────────────────────────────────────────────────┤ │ │ │ ┌──────────┐ propose ┌─────────┐ │ │ │ │──────────────▶│ │ │ │ │ (none) │ │ PENDING │◀────────┐ │ │ │ │ │ │ │ │ │ └──────────┘ └────┬────┘ │ │ │ │ │ counter │ │ ┌───────────────────┼──────────────┤ │ │ │ │ │ │ │ ▼ accept ▼ reject │ │ │ ┌──────────┐ ┌──────────┐ ┌──────────┐ │ │ │ ACCEPTED │ │ REJECTED │ │COUNTERED │ │ │ └────┬─────┘ └──────────┘ └──────────┘ │ │ │ │ │ ▼ (at resolution) │ │ ┌──────────┐ │ │ │ EXECUTED │ │ │ └──────────┘ │ │ │ │ ┌──────────┐ │ │ │ EXPIRED │◀─── (turn ends with PENDING) │ │ └──────────┘ │ │ │ └─────────────────────────────────────────────────────────────────────┘
8.3 Trade Validation
fn validate_trade(trade: &Trade, from: &Player, to: &Player) -> Result<(), TradeError> {
    // Sender has resources
    if !from.resources.can_afford(&trade.offer) {
        return Err(TradeError::InsufficientResources);
    }
    
    // Receiver has resources (for request)
    if !to.resources.can_afford(&trade.request) {
        return Err(TradeError::ReceiverCannotAfford);
    }
    
    // Not trading with self
    if from.id == to.id {
        return Err(TradeError::SelfTrade);
    }
    
    Ok(())
}
8.4 Broadcast Offers
Players can broadcast offers to all:

BROADCAST: Offering 3🌲 for 2⛏️ - any takers?
First player to accept gets the trade.

9. Terminal UI Specification
9.1 Charm Stack Components
Library	Import	Usage
Bubble Tea	github.com/charmbracelet/bubbletea	Core TUI framework
Lip Gloss	github.com/charmbracelet/lipgloss	Styling
Bubbles	github.com/charmbracelet/bubbles	Components
Harmonica	github.com/charmbracelet/harmonica	Animations
Log	github.com/charmbracelet/log	Styled logging
9.2 Screen Layout
┌────────────────────────────────────────────────────────────────────────────┐ │ HEX DOMINION │ T:7 │ PLANNING │ 0:47 │ Red (You) vs Blue [?]Help │ ├──────────────────────────────────────────────────────────┬─────────────────┤ │ │ RESOURCES │ │ ╱‾‾‾╲ ╱‾‾‾╲ ╱‾‾‾╲ │ 🌲 Wood: 5 │ │ ╱ 🌲2 ╲ ╱ ⛰3 ╲ ╱ 🌾1 ╲ │ ⛰ Stone: 3 │ │ ╲ [R] ╱ ╲ ╱ ╲ [B] ╱ │ ⛏️ Iron: 4 │ │ ╱‾‾‾╲‾‾‾╱‾‾‾╲ ╱‾‾‾╲ ╱‾‾‾╲ │ 💰 Gold: 2 │ │ ╱ ⛏️2 ╲ ╱ 🏔0 ╲╱ 💰2 ╲╱ ???╲ ├─────────────────┤ │ ╲[R]⚔3╱ ╲ ╱╲[R]🏰╱╲ ╱ │ UNITS │ │ ╲‾‾‾╱‾‾‾╲‾‾‾╱ ╲‾‾‾╱ ╲‾‾‾╱ │ ♟ Militia: 2 │ │ ╱ 🌲1?╲ ╱ ⛰2? ╲ │ ♞ Soldier: 1 │ │ ╲ [B?]╱ ╲ ╱ │ ♘ Cavalry: 0 │ │ ╲‾‾‾╱ ╲‾‾‾╱ │ ♜ Siege: 0 │ │ ├─────────────────┤ │ Cursor: (2,1) Mine │ Owned │ 3 Soldiers │ ORDERS QUEUED │ │ │ 1. Move 2→(3,1) │ │ │ 2. Build Fort │ ├──────────────────────────────────────────────────────────┴─────────────────┤ │ > move 2,1 3,1 │ ├────────────────────────────────────────────────────────────────────────────┤ │ [M]ove [B]uild [R]ecruit [T]rade [Q]ueue [C]ancel [Enter]Ready [Esc]Menu │ └────────────────────────────────────────────────────────────────────────────┘
9.3 Style Definitions
package render

import "github.com/charmbracelet/lipgloss"

var (
    // Base colors
    ColorPrimary   = lipgloss.Color("#874BFE")  // Purple
    ColorSecondary = lipgloss.Color("#7D56F4")
    ColorAccent    = lipgloss.Color("#FF6B6B")  // Red accent
    
    // Player colors
    PlayerColors = map[model.PlayerColor]lipgloss.Color{
        model.ColorRed:    lipgloss.Color("#FF6B6B"),
        model.ColorBlue:   lipgloss.Color("#4ECDC4"),
        model.ColorGreen:  lipgloss.Color("#2ECC71"),
        model.ColorYellow: lipgloss.Color("#F1C40F"),
    }
    
    // Terrain colors
    TerrainColors = map[model.Terrain]lipgloss.Color{
        model.TerrainPlains:    lipgloss.Color("#90EE90"),
        model.TerrainForest:    lipgloss.Color("#228B22"),
        model.TerrainMountain:  lipgloss.Color("#808080"),
        model.TerrainMine:      lipgloss.Color("#8B4513"),
        model.TerrainMarket:    lipgloss.Color("#FFD700"),
        model.TerrainWater:     lipgloss.Color("#4169E1"),
        model.TerrainWasteland: lipgloss.Color("#DEB887"),
    }
    
    // Visibility states
    StyleVisible = lipgloss.NewStyle().
        Foreground(lipgloss.Color("#FFFFFF"))
    
    StyleRemembered = lipgloss.NewStyle().
        Foreground(lipgloss.Color("#666666")).
        Italic(true)
    
    StyleUnknown = lipgloss.NewStyle().
        Foreground(lipgloss.Color("#333333"))
    
    // UI Chrome
    StyleBorder = lipgloss.NewStyle().
        BorderStyle(lipgloss.RoundedBorder()).
        BorderForeground(ColorPrimary)
    
    StyleHeader = lipgloss.NewStyle().
        Bold(true).
        Foreground(ColorPrimary).
        Background(lipgloss.Color("#1a1a2e")).
        Padding(0, 1)
    
    StyleSelected = lipgloss.NewStyle().
        Bold(true).
        Foreground(lipgloss.Color("#FFFFFF")).
        Background(ColorPrimary)
    
    StyleError = lipgloss.NewStyle().
        Foreground(lipgloss.Color("#FF0000")).
        Bold(true)
    
    StyleSuccess = lipgloss.NewStyle().
        Foreground(lipgloss.Color("#00FF00"))
    
    // Phase indicators
    StylePhasePlanning = lipgloss.NewStyle().
        Foreground(lipgloss.Color("#4ECDC4")).
        Bold(true)
    
    StylePhaseResolving = lipgloss.NewStyle().
        Foreground(lipgloss.Color("#FFD93D")).
        Bold(true).
        Blink(true)
    
    StylePhaseReveal = lipgloss.NewStyle().
        Foreground(lipgloss.Color("#FF6B6B")).
        Bold(true)
)

// Layout helpers
func Container(width, height int) lipgloss.Style {
    return lipgloss.NewStyle().
        Width(width).
        Height(height).
        Border(lipgloss.RoundedBorder()).
        BorderForeground(ColorPrimary)
}

func CenterHorizontal(width int, content string) string {
    return lipgloss.NewStyle().
        Width(width).
        Align(lipgloss.Center).
        Render(content)
}
9.4 Hex Rendering
package render

// HexCell renders a single hex in ASCII
func HexCell(h model.Hex, vis model.VisibilityState, selected bool) string {
    var style lipgloss.Style
    switch vis {
    case model.VisibilityVisible:
        style = StyleVisible
    case model.VisibilityRemembered:
        style = StyleRemembered
    case model.VisibilityUnknown:
        style = StyleUnknown
    }
    
    if selected {
        style = style.Copy().Background(ColorPrimary)
    }
    
    // Top
    top := "╱‾‾‾╲"
    
    // Middle (terrain + yield)
    var mid string
    if vis == model.VisibilityUnknown {
        mid = "╱ ??? ╲"
    } else {
        terrain := h.Terrain.Symbol()
        yield := terrainYield(h.Terrain)
        mid = fmt.Sprintf("╱%s%d╲", terrain, yield)
    }
    
    // Bottom (owner + units/building)
    var bot string
    if vis == model.VisibilityUnknown {
        bot = "╲     ╱"
    } else {
        owner := ownerSymbol(h.Owner)
        extra := ""
        if h.Building != nil {
            extra = buildingSymbol(h.Building.Type)
        }
        bot = fmt.Sprintf("╲%s%s╱", owner, extra)
    }
    
    return style.Render(lipgloss.JoinVertical(
        lipgloss.Center,
        top, mid, bot,
    ))
}

// HexGrid renders the full hex map
func HexGrid(hexes []model.Hex, visibility map[uint64]model.VisibilityState, cursor model.Coord) string {
    // Implementation: offset rendering for hex grid
    // Row-by-row with appropriate indentation
    // See full implementation in client/render/hex.go
}
9.5 Animation System
package render

import (
    "github.com/charmbracelet/harmonica"
    "time"
)

type Animator struct {
    spring harmonica.Spring
}

func NewAnimator() *Animator {
    return &Animator{
        spring: harmonica.NewSpring(harmonica.FPS(60), 6.0, 0.5),
    }
}

// Combat animation: flash red, shake
func (a *Animator) CombatEffect(hexCoord model.Coord) tea.Cmd {
    return tea.Sequence(
        a.flash(hexCoord, lipgloss.Color("#FF0000"), 100*time.Millisecond),
        a.shake(hexCoord, 3, 50*time.Millisecond),
    )
}

// Movement animation: smooth transition
func (a *Animator) MoveUnit(from, to model.Coord) tea.Cmd {
    // Interpolate position over 300ms
    return a.interpolate(from, to, 300*time.Millisecond)
}

// Capture animation: pulse ownership color
func (a *Animator) CaptureEffect(hexCoord model.Coord, color model.PlayerColor) tea.Cmd {
    return a.pulse(hexCoord, PlayerColors[color], 3, 150*time.Millisecond)
}
9.6 Key Bindings
package input

import "github.com/charmbracelet/bubbles/key"

type KeyMap struct {
    // Navigation
    Up     key.Binding
    Down   key.Binding
    Left   key.Binding
    Right  key.Binding
    
    // Actions
    Move    key.Binding
    Build   key.Binding
    Recruit key.Binding
    Trade   key.Binding
    
    // Order management
    Queue  key.Binding
    Cancel key.Binding
    Ready  key.Binding
    
    // UI
    Help   key.Binding
    Quit   key.Binding
    Menu   key.Binding
}

var DefaultKeyMap = KeyMap{
    Up:     key.NewBinding(key.WithKeys("w", "up"), key.WithHelp("w/↑", "up")),
    Down:   key.NewBinding(key.WithKeys("s", "down"), key.WithHelp("s/↓", "down")),
    Left:   key.NewBinding(key.WithKeys("a", "left"), key.WithHelp("a/←", "left")),
    Right:  key.NewBinding(key.WithKeys("d", "right"), key.WithHelp("d/→", "right")),
    
    Move:    key.NewBinding(key.WithKeys("m"), key.WithHelp("m", "move units")),
    Build:   key.NewBinding(key.WithKeys("b"), key.WithHelp("b", "build")),
    Recruit: key.NewBinding(key.WithKeys("r"), key.WithHelp("r", "recruit")),
    Trade:   key.NewBinding(key.WithKeys("t"), key.WithHelp("t", "trade")),
    
    Queue:  key.NewBinding(key.WithKeys("q"), key.WithHelp("q", "show queue")),
    Cancel: key.NewBinding(key.WithKeys("c"), key.WithHelp("c", "cancel order")),
    Ready:  key.NewBinding(key.WithKeys("enter"), key.WithHelp("enter", "ready")),
    
    Help:   key.NewBinding(key.WithKeys("?"), key.WithHelp("?", "help")),
    Quit:   key.NewBinding(key.WithKeys("ctrl+c"), key.WithHelp("ctrl+c", "quit")),
    Menu:   key.NewBinding(key.WithKeys("esc"), key.WithHelp("esc", "menu")),
}
9.7 Command Parser
package input

import "regexp"

type Command struct {
    Type CommandType
    Args []string
}

type CommandType int

const (
    CmdMove CommandType = iota
    CmdBuild
    CmdRecruit
    CmdTrade
    CmdCancel
    CmdReady
    CmdHelp
)

var commandPatterns = map[*regexp.Regexp]CommandType{
    regexp.MustCompile(`^move\s+(\d+,\d+)\s+(\d+,\d+)$`):  CmdMove,
    regexp.MustCompile(`^build\s+(\w+)(?:\s+(\d+,\d+))?$`): CmdBuild,
    regexp.MustCompile(`^recruit\s+(\w+)(?:\s+(\d+,\d+))?$`): CmdRecruit,
    regexp.MustCompile(`^trade\s+(.+)$`): CmdTrade,
    regexp.MustCompile(`^cancel(?:\s+(\d+))?$`): CmdCancel,
    regexp.MustCompile(`^ready$`): CmdReady,
    regexp.MustCompile(`^help|\?$`): CmdHelp,
}

func Parse(input string) (*Command, error) {
    input = strings.TrimSpace(strings.ToLower(input))
    
    for pattern, cmdType := range commandPatterns {
        if matches := pattern.FindStringSubmatch(input); matches != nil {
            return &Command{
                Type: cmdType,
                Args: matches[1:],
            }, nil
        }
    }
    
    return nil, fmt.Errorf("unknown command: %s", input)
}
10. SpacetimeDB Integration
10.1 Server Module Setup
// server/src/lib.rs

use spacetimedb::{spacetimedb, ReducerContext, Identity, Timestamp};

mod schema;
mod reducers;
mod logic;
mod mapgen;

pub use schema::*;
pub use reducers::*;
10.2 Reducer Implementations
// server/src/reducers/game.rs

use spacetimedb::spacetimedb;
use crate::schema::*;
use crate::logic::*;
use crate::mapgen::*;

#[spacetimedb(reducer)]
pub fn create_game(ctx: &ReducerContext, settings: GameSettings) -> Result<u64, String> {
    let game_id = generate_id();
    
    let game = Game {
        id: game_id,
        phase: GamePhase::Lobby,
        turn: 0,
        turn_deadline: Timestamp::UNIX_EPOCH,
        settings,
        winner: None,
        created_at: ctx.timestamp,
    };
    
    Game::insert(game)?;
    
    // Create host player
    let player = Player {
        id: generate_id(),
        game_id,
        identity: ctx.sender,
        name: "Host".into(),
        color: PlayerColor::Red,
        resources: Resources::starting(),
        is_ready: false,
        is_eliminated: false,
        connected: true,
    };
    
    Player::insert(player)?;
    
    log::info!("Game {} created by {:?}", game_id, ctx.sender);
    Ok(game_id)
}

#[spacetimedb(reducer)]
pub fn join_game(ctx: &ReducerContext, game_id: u64, name: String) -> Result<u64, String> {
    let game = Game::filter_by_id(&game_id)
        .ok_or("Game not found")?;
    
    if game.phase != GamePhase::Lobby {
        return Err("Game already started".into());
    }
    
    let player_count = Player::filter_by_game_id(&game_id).count();
    if player_count >= game.settings.max_players as usize {
        return Err("Game is full".into());
    }
    
    let color = next_available_color(game_id);
    let player = Player {
        id: generate_id(),
        game_id,
        identity: ctx.sender,
        name,
        color,
        resources: Resources::starting(),
        is_ready: false,
        is_eliminated: false,
        connected: true,
    };
    
    Player::insert(player.clone())?;
    
    GameEvent::insert(GameEvent {
        id: generate_id(),
        game_id,
        turn: 0,
        event_type: EventType::PlayerJoined,
        data: serde_json::to_string(&player).unwrap(),
        timestamp: ctx.timestamp,
    })?;
    
    Ok(player.id)
}

#[spacetimedb(reducer)]
pub fn start_game(ctx: &ReducerContext, game_id: u64) -> Result<(), String> {
    let mut game = Game::filter_by_id(&game_id)
        .ok_or("Game not found")?;
    
    // Verify caller is host (first player)
    let players: Vec<_> = Player::filter_by_game_id(&game_id).collect();
    if players.is_empty() || players[0].identity != ctx.sender {
        return Err("Only host can start game".into());
    }
    
    if players.len() < 2 {
        return Err("Need at least 2 players".into());
    }
    
    // Generate map
    let hexes = generate_map(game_id, &game.settings, players.len());
    for hex in hexes {
        Hex::insert(hex)?;
    }
    
    // Assign starting positions
    assign_starting_positions(game_id, &players)?;
    
    // Start game
    game.phase = GamePhase::Planning;
    game.turn = 1;
    game.turn_deadline = ctx.timestamp + Duration::from_secs(game.settings.turn_time_secs as u64);
    Game::update(game)?;
    
    // Schedule turn resolution
    schedule_turn_resolution(game_id, game.turn_deadline);
    
    Ok(())
}
10.3 Turn Resolution
// server/src/reducers/turn.rs

#[spacetimedb(reducer)]
pub fn player_ready(ctx: &ReducerContext, game_id: u64) -> Result<(), String> {
    let mut player = get_player_by_identity(game_id, ctx.sender)?;
    player.is_ready = true;
    Player::update(player)?;
    
    // Check if all players ready
    let all_ready = Player::filter_by_game_id(&game_id)
        .all(|p| p.is_ready || p.is_eliminated);
    
    if all_ready {
        resolve_turn_now(game_id)?;
    }
    
    Ok(())
}

#[spacetimedb(reducer)]
pub fn resolve_turn(ctx: &ReducerContext, game_id: u64, turn: u32) -> Result<(), String> {
    let mut game = Game::filter_by_id(&game_id)
        .ok_or("Game not found")?;
    
    // Verify this is the current turn (prevent duplicate resolution)
    if game.turn != turn || game.phase != GamePhase::Planning {
        return Ok(()); // Already resolved or wrong phase
    }
    
    game.phase = GamePhase::Resolving;
    Game::update(game.clone())?;
    
    // 1. Harvest resources
    harvest_resources(game_id)?;
    
    // 2. Process build orders
    let build_orders = Order::filter_by_game_turn(game_id, turn, OrderType::Build);
    for order in build_orders {
        execute_build_order(order)?;
    }
    
    // 3. Process recruit orders
    let recruit_orders = Order::filter_by_game_turn(game_id, turn, OrderType::Recruit);
    for order in recruit_orders {
        execute_recruit_order(order)?;
    }
    
    // 4. Process movement
    let move_orders = Order::filter_by_game_turn(game_id, turn, OrderType::Move);
    execute_all_movement(game_id, move_orders)?;
    
    // 5. Resolve combat
    resolve_all_combat(game_id)?;
    
    // 6. Execute trades
    execute_accepted_trades(game_id, turn)?;
    
    // 7. Update visibility
    update_visibility_cache(game_id)?;
    
    // 8. Check victory
    if let Some(winner) = check_victory(game_id, &game.settings) {
        game.winner = Some(winner);
        game.phase = GamePhase::Ended;
        Game::update(game)?;
        return Ok(());
    }
    
    // 9. Transition to reveal phase
    game.phase = GamePhase::Reveal;
    Game::update(game)?;
    
    // Schedule next planning phase
    schedule_planning_phase(game_id, Duration::from_secs(10));
    
    Ok(())
}
10.4 Go Client SDK Usage
// client/network/client.go

package network

import (
    "context"
    "github.com/clockworklabs/spacetimedb-go-sdk/spacetimedb"
)

type GameClient struct {
    conn    *spacetimedb.Connection
    gameID  uint64
    player  *model.Player
    
    // Callbacks
    OnGameUpdate    func(game model.Game)
    OnHexUpdate     func(hex model.Hex)
    OnUnitUpdate    func(unit model.Unit)
    OnOrderUpdate   func(order model.Order)
    OnTradeUpdate   func(trade model.Trade)
    OnPhaseChange   func(phase model.GamePhase)
}

func NewGameClient(host string, gameID uint64) (*GameClient, error) {
    conn, err := spacetimedb.Connect(context.Background(), host, "hex_dominion")
    if err != nil {
        return nil, err
    }
    
    client := &GameClient{
        conn:   conn,
        gameID: gameID,
    }
    
    // Subscribe to tables with visibility filtering
    conn.Subscribe("games", spacetimedb.Where("id", "=", gameID))
    conn.Subscribe("players", spacetimedb.Where("game_id", "=", gameID))
    // Hexes and units filtered server-side by visibility
    conn.Subscribe("visible_hexes", spacetimedb.Where("game_id", "=", gameID))
    conn.Subscribe("visible_units", spacetimedb.Where("game_id", "=", gameID))
    conn.Subscribe("orders", spacetimedb.Where("game_id", "=", gameID).And("player_id", "=", client.playerID()))
    conn.Subscribe("trades", spacetimedb.Where("game_id", "=", gameID))
    
    // Set up row callbacks
    conn.OnInsert("games", client.handleGameInsert)
    conn.OnUpdate("games", client.handleGameUpdate)
    conn.OnInsert("visible_hexes", client.handleHexInsert)
    // ... etc
    
    return client, nil
}

func (c *GameClient) QueueMove(unitIDs []uint64, targetHex uint64) error {
    return c.conn.Call("queue_move_order", c.gameID, unitIDs, targetHex)
}

func (c *GameClient) QueueBuild(hexID uint64, buildingType string) error {
    return c.conn.Call("queue_build_order", c.gameID, hexID, buildingType)
}

func (c *GameClient) QueueRecruit(hexID uint64, unitType string) error {
    return c.conn.Call("queue_recruit_order", c.gameID, hexID, unitType)
}

func (c *GameClient) MarkReady() error {
    return c.conn.Call("player_ready", c.gameID)
}

func (c *GameClient) ProposeTrade(to *uint64, offer, request model.Resources) error {
    return c.conn.Call("propose_trade", c.gameID, to, offer, request)
}
11. Bot AI
11.1 Architecture
// bot/ai/evaluator.go

package ai

type BoardEvaluator struct {
    game   *model.Game
    player *model.Player
}

// Evaluate current board state (higher = better for player)
func (e *BoardEvaluator) Evaluate() float64 {
    score := 0.0
    
    // Territory control
    ownedHexes := e.countOwnedHexes()
    totalHexes := e.countTotalHexes()
    score += float64(ownedHexes) / float64(totalHexes) * 100
    
    // Resource production
    score += float64(e.resourceIncome()) * 2
    
    // Military strength
    score += float64(e.totalUnitStrength()) * 3
    
    // Strategic positions
    score += e.evaluatePositions()
    
    // Threat assessment (negative)
    score -= e.evaluateThreats() * 2
    
    return score
}

// Evaluate a hypothetical order
func (e *BoardEvaluator) EvaluateOrder(order model.Order) float64 {
    // Simulate order execution
    simulated := e.simulate(order)
    return simulated.Evaluate() - e.Evaluate()
}
11.2 Strategy Interface
// bot/ai/strategies/strategy.go

package strategies

type Strategy interface {
    Name() string
    GenerateOrders(state *model.GameState, player *model.Player) []model.Order
}

// Aggressive: prioritize expansion and combat
type AggressiveStrategy struct{}

func (s *AggressiveStrategy) GenerateOrders(state *model.GameState, player *model.Player) []model.Order {
    orders := []model.Order{}
    
    // 1. Attack any vulnerable enemy hexes
    orders = append(orders, s.planAttacks(state, player)...)
    
    // 2. Recruit military units
    orders = append(orders, s.planRecruitment(state, player)...)
    
    // 3. Expand to unclaimed hexes
    orders = append(orders, s.planExpansion(state, player)...)
    
    return orders
}

// Defensive: turtle and build economy
type DefensiveStrategy struct{}

// Economic: focus on resource generation
type EconomicStrategy struct{}
11.3 Bot Runner
// bot/main.go

package main

import (
    "flag"
    "log"
    
    "hex-dominion/bot/ai"
    "hex-dominion/bot/ai/strategies"
    "hex-dominion/client/network"
)

func main() {
    host := flag.String("host", "localhost:3000", "SpacetimeDB host")
    gameID := flag.Uint64("game", 0, "Game ID to join")
    strategy := flag.String("strategy", "aggressive", "AI strategy")
    flag.Parse()
    
    client, err := network.NewGameClient(*host, *gameID)
    if err != nil {
        log.Fatal(err)
    }
    
    var strat strategies.Strategy
    switch *strategy {
    case "aggressive":
        strat = &strategies.AggressiveStrategy{}
    case "defensive":
        strat = &strategies.DefensiveStrategy{}
    case "economic":
        strat = &strategies.EconomicStrategy{}
    }
    
    bot := ai.NewBot(client, strat)
    
    // Run game loop
    for {
        select {
        case <-client.OnPhaseChange:
            if client.Game().Phase == model.PhasePlanning {
                orders := bot.DecideOrders()
                for _, order := range orders {
                    client.QueueOrder(order)
                }
                client.MarkReady()
            }
        case <-client.OnGameEnd:
            log.Printf("Game ended. Winner: %v", client.Game().Winner)
            return
        }
    }
}
12. Testing
12.1 Unit Tests (Server)
// server/tests/combat_tests.rs

#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_attacker_wins() {
        let attackers = vec![
            Unit { unit_type: UnitType::Soldier, .. },
            Unit { unit_type: UnitType::Soldier, .. },
        ];
        let defenders = vec![
            Unit { unit_type: UnitType::Militia, .. },
        ];
        let hex = Hex { terrain: Terrain::Plains, building: None, .. };
        
        let result = resolve_combat(&hex, attackers, defenders);
        
        assert_eq!(result.winner, CombatWinner::Attacker);
        assert!(result.hex_captured);
        assert_eq!(result.defender_losses.len(), 1);
    }
    
    #[test]
    fn test_defender_wins_tie() {
        let attackers = vec![
            Unit { unit_type: UnitType::Soldier, .. },
        ];
        let defenders = vec![
            Unit { unit_type: UnitType::Soldier, .. },
        ];
        let hex = Hex { terrain: Terrain::Plains, building: None, .. };
        
        let result = resolve_combat(&hex, attackers, defenders);
        
        assert_eq!(result.winner, CombatWinner::Defender);
        assert!(!result.hex_captured);
    }
    
    #[test]
    fn test_fort_defense_bonus() {
        let attackers = vec![
            Unit { unit_type: UnitType::Soldier, .. },
            Unit { unit_type: UnitType::Soldier, .. },
        ];
        let defenders = vec![
            Unit { unit_type: UnitType::Militia, .. },
        ];
        let hex = Hex { 
            terrain: Terrain::Plains, 
            building: Some(Building { building_type: BuildingType::Fort, .. }),
            .. 
        };
        
        // 4 attack vs 1 + 3 fort = 4 defense = tie = defender wins
        let result = resolve_combat(&hex, attackers, defenders);
        
        assert_eq!(result.winner, CombatWinner::Defender);
    }
}
12.2 Integration Tests
// server/tests/integration_tests.rs

#[spacetimedb::test]
async fn test_full_game_flow() {
    let db = TestDatabase::new().await;
    
    // Create game
    let game_id = db.call("create_game", default_settings()).await?;
    
    // Join second player
    db.set_sender(player2_identity());
    db.call("join_game", (game_id, "Player2")).await?;
    
    // Start game
    db.set_sender(player1_identity());
    db.call("start_game", game_id).await?;
    
    // Verify game started
    let game = db.query::<Game>(game_id).await?;
    assert_eq!(game.phase, GamePhase::Planning);
    assert_eq!(game.turn, 1);
    
    // Queue orders
    db.call("queue_build_order", (game_id, hex_id, "outpost")).await?;
    db.call("player_ready", game_id).await?;
    
    db.set_sender(player2_identity());
    db.call("player_ready", game_id).await?;
    
    // Verify turn resolved
    let game = db.query::<Game>(game_id).await?;
    assert_eq!(game.turn, 2);
    
    // Verify build executed
    let hex = db.query::<Hex>(hex_id).await?;
    assert!(hex.building.is_some());
}
12.3 Bot vs Bot Simulation
#!/bin/bash
# scripts/simulate.sh

# Run 100 bot vs bot games and collect statistics

RESULTS_FILE="simulation_results.json"
GAMES=100

echo "Running $GAMES simulated games..."

for i in $(seq 1 $GAMES); do
    # Start server with fresh DB
    spacetime start --reset &
    SERVER_PID=$!
    sleep 2
    
    # Create game
    GAME_ID=$(curl -s localhost:3000/create_game | jq -r '.game_id')
    
    # Start bots
    ./bot --game $GAME_ID --strategy aggressive &
    BOT1_PID=$!
    ./bot --game $GAME_ID --strategy defensive &
    BOT2_PID=$!
    
    # Wait for game to end (timeout 10 min)
    timeout 600 wait $BOT1_PID $BOT2_PID
    
    # Collect results
    curl -s localhost:3000/game/$GAME_ID/result >> $RESULTS_FILE
    
    # Cleanup
    kill $SERVER_PID 2>/dev/null
done

# Analyze results
echo "=== SIMULATION RESULTS ==="
jq -s '
    {
        total_games: length,
        aggressive_wins: [.[] | select(.winner_strategy == "aggressive")] | length,
        defensive_wins: [.[] | select(.winner_strategy == "defensive")] | length,
        avg_turns: ([.[] | .turns] | add / length),
        avg_game_time_secs: ([.[] | .duration_secs] | add / length)
    }
' $RESULTS_FILE
13. Milestones
13.1 Phase 1: Foundation (MVP)
Goal: 2-player game, fixed map, basic combat, TUI

Track	Issues	Est. Days
Server Schema	3	2
Core Reducers	4	3
Basic Game Logic	5	4
TUI Framework	4	3
Hex Rendering	3	2
Integration	2	2
Total	21	~16
Deliverable: Playable 2-player game via terminal

13.2 Phase 2: Core Features
Goal: Fog of war, trading, procedural maps

Track	Issues	Est. Days
Visibility System	4	3
Trade System	4	3
Map Generation	3	2
UI Enhancements	3	2
Total	14	~10
13.3 Phase 3: Polish
Goal: Bots, 3-4 player, animations, balance

Track	Issues	Est. Days
Bot AI	5	4
Multi-player Support	3	2
Animations	3	2
Balance Testing	3	3
Documentation	2	1
Total	16	~12
14. Glossary
Term	Definition
Axial Coordinates	(q, r) hex grid coordinate system
Fog of War	Hidden information; unseen hexes
Hex	Single tile on the game map
Order	Queued action during planning phase
Planning Phase	Time when players queue orders
Reducer	SpacetimeDB function that modifies state
Resolution	Server processing all simultaneous orders
Reveal Phase	Showing results of resolution
Subscription	Real-time data sync from server to client
Turn	One full cycle: plan → resolve → reveal
Appendix A: ASCII Hex Reference
Single hex: ╱‾‾‾╲ ╱ ╲ ╲ ╱ ╲___╱ With content: ╱‾‾‾╲ ╱ 🌲2 ╲ ╲[R]⚔3╱ ╲___╱ Grid alignment: ╱‾‾‾╲ ╱‾‾‾╲ ╱ 0,0 ╲ ╱ 1,0 ╲ ╲ ╱ ╲ ╱ ╱‾‾‾╲‾‾‾╱‾‾‾╲‾‾‾╱‾‾‾╲ ╱ 0,1 ╲ ╱ 1,1 ╲ ╱ 2,1 ╲ ╲ ╱ ╲ ╱ ╲ ╱ ╲‾‾‾╱ ╲‾‾‾╱ ╲‾‾‾╱
Appendix B: Resource Costs Quick Reference
BUILDINGS: Outpost 2🌲 1⛰ Fort 3⛰ 2⛏️ Barracks 2🌲 2⛏️ Market 3🌲 2💰 Watchtower 2⛰ 1💰 UNITS: Militia 1🌲 1⛏️ Soldier 2⛏️ 1💰 Cavalry 2⛏️ 2💰 Siege 3⛏️ 3💰
SPEC.md v1.0 — Hex Dominion Last updated: 2026-03-13
