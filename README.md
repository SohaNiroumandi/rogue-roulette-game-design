# [Rogue Roulette](https://zhila.itch.io/rogue-roulette): Game Design & Development (Unity)

**🎮 Play now: [zhila.itch.io/rogue-roulette](https://zhila.itch.io/rogue-roulette)**

*No download needed. Runs in desktop browsers.*

A 2D survival roguelike, designed and developed in Unity. The player must outlast a timer in each room, dodging bullets, lasers, spikes, wind and enemies. At any moment they can spin a roulette wheel that grants a random buff or debuff. Every playtest session streamed gameplay telemetry to a Firebase database, and those data drove the balancing between milestones.

![Gameplay: spinning the wheel and triggering slow motion](media/gameplay_slow_motion.gif)

> The source code lives in a private team repository. This repository documents the design, architecture, analytics pipeline and iteration process.

## Gameplay

| | |
|---|---|
| **Goal** | Survive each room until the timer runs out, then move on to the next level |
| **Controls** | A / D move · W or Space jump · **E spin the wheel** · Tab show the wheel |
| **Wheel** | Spins are paid for with coins and land on a random effect: slow motion, heal, defense boost, shield, sword, jump boost, wind removal, bullet removal, or a debuff |
| **Hazards** | Spinning, aimed and tracking bullet spawners; lasers; spikes; wind fans that push the player; periodically spawning enemies; a boss bullet |
| **Platforms** | Normal, falling, slow (reduces speed), sticky (reduces jump), slow-sticky, and moving elevators |
| **Economy** | Coins spawn during each level and carry over between levels to pay for future spins |
| **Progression** | Six levels selectable from a level-select menu, plus a mandatory tutorial with contextual tips |

## Architecture

Unity 2022.3 (C#, 2D), new Input System, TextMeshPro, Unity UI, built for WebGL. The scripts are organised by system:

```
Assets/Scripts/
├── Input/        PlayerController (movement, jump, health, damage and invincibility frames, trap-specific damage)
│                 PlayerControls (generated Input System action map: WASD, Jump)
├── WheelSpin.cs  physics-driven wheel (random rotation power, deceleration, result lookup),
│                 timed buff coroutines (slow motion, wind removal, jump cooldown, shield)
├── Buffs/        Shield, Sword, SwordAnim
├── Traps/        Bullet, BulletSpawner (Spin / Track patterns, firing rate, cooldown), Laser (raycast, activation timer)
├── Obstacle/     Wind, PlayerWind, RotateFan, Spike, SpawnEnemy, CircleEnemy, Coin
├── Platforms/    FallingPlatform, SlowPlatform, StickyPlatform, SlowStickyPlatform, Elevator
├── TimerScript.cs           level timer, slider UI, progression to the next level
├── CoinSpawner.cs           coin spawning and fade-out
├── GlobalValues.cs          state kept across scenes (coins carried over, time scale, tutorial flags)
├── LevelSelectScript.cs, MainMenu.cs, MandatoryTutorial.cs, GameOver/
├── MainCamera.cs            aspect-ratio rescaling for different browser sizes
└── Analytics.cs             telemetry collection and publishing (see below)
```

## Analytics pipeline

Telemetry goes from the WebGL build to a Firebase Realtime Database through its REST API. The game uses REST rather than the Firebase Unity SDK, which has no WebGL support.

```mermaid
flowchart LR
    G[Gameplay events<br/>WheelSpin · PlayerController · Traps] --> A[Analytics.cs<br/>builds typed records]
    A -->|JSON POST via RestClient<br/>Proyecto26 + RSG Promises| F[(Firebase<br/>Realtime Database)]
    F --> N[Export →<br/>aggregation & plots]
    N --> D[Design changes<br/>per milestone]
```

| Endpoint | Record | Fields | Question it answers |
|---|---|---|---|
| `/Wheel` | `WheelAnalytics` | time remaining, coin count, health left, coins from last level | When and in what state do players decide to spin? |
| `/Traps` | `TrapsData` | deaths by spike, laser, bullet, enemy (per level) | Which hazard is killing players, and where? |
| `/PlayerLocation` | `PlayerLocationAnalytics` | player position | Where do players stand, and which areas are never used? |
| `/BuffsAnalytics` | `BuffsAnalytics` | count of each buff received, plus win/lose outcome | Do any buffs actually help players win? |

Requests are asynchronous and promise-based, with retry handling (Proyecto26 RestClient), so logging never blocks the game loop.

## Data-driven iteration

The game shipped six playable builds, and each one added systems in response to playtest feedback and telemetry:

| Milestone | What changed |
|---|---|
| Alpha progress check | Core loop: player controller, wheel spin, timer, coins, wind fans, spikes, bullet spawners, lasers |
| **Alpha** | Firebase analytics added (wheel, traps, player location); shield and sword buffs; health bar; enemies; falling, slow and sticky platforms; mandatory tutorial |
| Beta progress check | Level-select menu |
| **Beta** | Buff analytics; tracking bullet spawners; wind and bullet removal buffs; elevators; contextual tutorials |
| Gold progress check | **Slow motion, heal and defense buffs** replace the less useful buffs |
| **Gold** | Final balancing; background music |

**Gold-milestone review:** three issues, each with player feedback, telemetry and a fix ([slides](docs/gold_milestone_playtest_review.pdf)).

1. **Buffs felt irrelevant.** Players said the buffs "didn't help much", and the buff analytics showed coins, sword and wind removal turning up more often in lost runs than in won ones. **Fix:** wind removal, coin rewards and jump boost were replaced with slow motion, health recovery and increased defense.
2. **Too many bullets.** HP drained too fast for players to think about spinning the wheel. **Fix:** fewer bullet spawners and a lower firing rate.
3. **Difficulty spike in later levels.** Wins fell with every level, and from level 3 on losses outnumbered wins. Deaths by laser appear in levels 5–6. **Fix:** lasers deal less damage, and later levels have fewer traps.

| Buffs vs outcome | Deaths by hazard per level | Win/loss per level |
|---|---|---|
| ![](analytics/buffs_by_outcome.png) | ![](analytics/deaths_by_trap_per_level.png) | ![](analytics/win_loss_per_level.png) |

| Before: bullet density | After |
|---|---|
| ![](media/bullets_before.png) | ![](media/bullets_after.png) |

## Tools

Unity 2022.3 · C# · Unity Input System · TextMeshPro · WebGL · Firebase Realtime Database (REST) · Proyecto26 RestClient · RSG Promises · itch.io and GitHub Pages (hosting)
