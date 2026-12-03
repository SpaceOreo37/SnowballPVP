<div align="center">

# ❄️ Snowball PvP

**A fast, first-person multiplayer snowball fight that runs in your browser.**

Sprint, dash and dodge through a snowy forest, take cover around the central fort,
and be the last one standing on the leaderboard.

![Three.js](https://img.shields.io/badge/Three.js-r160-black?logo=three.js)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?logo=socket.io)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white)
![Physics](https://img.shields.io/badge/Physics-cannon--es-orange)
![Vibe Jam 2025](https://img.shields.io/badge/Vibe%20Jam-2025-ff69b4)

### [▶ Play now at sportsduel.app](https://sportsduel.app)

No download or account needed. Open the link, type a name and start throwing.

</div>

<!-- Tip: drop a screenshot or GIF of a fight at public/assets/screenshot.png and uncomment the line below. -->
<!-- ![Snowball PvP gameplay](public/assets/screenshot.png) -->

---

## Contents

- [Features](#features)
- [Controls](#controls)
- [How a match works](#how-a-match-works)
- [Run it yourself](#run-it-yourself)
- [Playing with friends](#playing-with-friends)
- [Project structure](#project-structure)
- [How it works](#how-it-works)
- [Tweaking the game](#tweaking-the-game)
- [Known limitations](#known-limitations)
- [Credits](#credits)

## Features

- **First-person snowball combat**: snowballs are real physics objects with their own arc and travel time, so you have to lead your shots.
- **Real-time multiplayer**: everyone connected to the server plays in the same arena, with name tags floating over each player.
- **A movement kit**: sprint, dash (on the ground or in the air), jump and crouch to dodge incoming fire.
- **Ammo to manage**: you carry 10 snowballs and have to reload. You get a full magazine every time you respawn.
- **A real arena**: a 400 × 400 snowy field with about 500 trees, two rings of cover blocks around a central fort, boundary walls and fog.
- **A full HUD**: health, sprint, ammo and dash bars, your coordinates, a kill counter, a live kill feed and a leaderboard.
- **Quick respawns**: you're back in 3 seconds after being knocked out, at a random spot away from the fort.
- **Pause menu**: press Esc to step away, and other players won't see you while you're paused.
- **Runs in the browser**: nothing to install for players. Three.js and cannon-es load straight from a CDN.

## Controls

| Action | Key |
| --- | --- |
| Move | **W A S D** or **arrow keys** |
| Look around | **Mouse** |
| Throw a snowball | **Left click** |
| Jump | **Space** |
| Sprint | **E** (hold, up to 5 seconds) |
| Dash | **Q** (2-second cooldown, works in the air) |
| Crouch | **Shift** |
| Reload | **R** (takes 3 seconds) |
| Pause / resume | **Esc** |

> Click the game window to lock your mouse to it. Press **Esc** to release it.

## How a match works

1. Type a name (up to 20 characters) on the title screen and press **Play**.
2. You spawn at a random spot on the map.
3. Each snowball hit does **30 damage** and everyone has **100 health**, so **4 hits** knocks a player out.
4. Whoever lands the knockout gets the kill. It shows up in the kill feed and on the leaderboard.
5. Knocked-out players respawn **3 seconds** later with full health and a full set of snowballs.

There's no timer and no round end: it's a free-for-all that keeps going for as long as people are connected.

## Run it yourself

Just want to play? Go to **[sportsduel.app](https://sportsduel.app)**. These steps are for running your own copy, for example to change the game.

**You'll need** [Node.js](https://nodejs.org/) (v16 or newer) and npm.

```bash
git clone https://github.com/SpaceOreo37/SnowballPVP.git
cd SnowballPVP
npm install
npm start
```

Then open **http://localhost:3000** in your browser.

To have the server restart on its own whenever you change a file (uses `nodemon`):

```bash
npm run dev
```

The server uses port `3000` unless you set a different one with the `PORT` environment variable:

```bash
PORT=8080 npm start
```

## Playing with friends

The easiest way is to send your friends **[sportsduel.app](https://sportsduel.app)**: everyone who opens it joins the same arena.

If you're running your own server, every browser tab connected to it is in the same game.

- **Same Wi-Fi:** start the server, find your computer's local IP address (for example `192.168.1.20`), and have your friends open `http://192.168.1.20:3000`.
- **Over the internet:** to host your own copy, deploy it to any host that runs Node.js and supports WebSockets (Render, Railway, Fly.io and similar all work). The server reads `PORT` from the environment, so you usually don't need to change anything.
- **Testing on your own:** open two browser windows side by side and fight yourself.

## Project structure

```
SnowballPVP/
├── server.js            # Express + Socket.IO server: players, hits, kills, respawns, map layout
├── package.json
└── public/              # Everything the browser loads
    ├── index.html       # Title screen, HUD, pause menu, death screen, styles
    ├── game.js          # The game: rendering, physics, controls, networking
    ├── js/
    │   └── map.js       # Boundary walls and the central fort
    └── assets/
        └── Ad_VibeJam2025.png
```

## How it works

| Layer | Tech | What it does |
| --- | --- | --- |
| Rendering | [Three.js](https://threejs.org/) r160 | Draws the 3D scene. Trees, walls and cover blocks use instanced meshes so 500+ objects stay fast. |
| Physics | [cannon-es](https://github.com/pmndrs/cannon-es) | Player movement, collisions and snowball flight, stepped at 60 Hz. |
| Networking | [Socket.IO](https://socket.io/) | Sends positions, throws, hits and kills between players in real time. |
| Server | [Express](https://expressjs.com/) | Serves the `public/` folder and hosts the Socket.IO connection. |

### The server keeps score

The server builds the map **once** when it starts, so every player sees the same trees and cover. It also keeps track of each player's health, kill count and whether they're alive. Clients handle their own movement and tell the server when they've hit someone. The server then applies the damage, awards the kill, and schedules the respawn.

```mermaid
sequenceDiagram
    participant A as Thrower
    participant S as Server
    participant B as Everyone else
    A->>S: throwSnowball (position, velocity)
    S-->>B: snowballThrown
    A->>S: playerHit (target, shooter)
    S-->>B: playerHit (new health)
    Note over S: Health hits 0
    S-->>B: killUpdate + playerDeath
    Note over S: 3 seconds later
    S-->>B: playerRespawn (new position, full health)
```

<details>
<summary><b>All Socket.IO events</b></summary>

| Event | Direction | Purpose |
| --- | --- | --- |
| `mapData` | server → client | The tree and cover layout, sent as soon as you connect |
| `playerName` | client → server | Joins the game with your chosen name |
| `currentPlayers` | server → client | Everyone already in the game |
| `newPlayer` | server → others | Someone joined |
| `playerMove` / `playerMoved` | client → server → others | Position and rotation updates |
| `throwSnowball` / `snowballThrown` | client → server → others | A snowball was thrown |
| `playerHit` | both ways | A hit was reported, then the new health is broadcast |
| `killUpdate` | server → all | A kill, for the kill feed and leaderboard |
| `playerDeath` | server → all | A player was knocked out |
| `playerRespawn` | server → all | A player is back, with their spawn point |
| `playerPaused` / `playerHidden` | client → server → others | Hides a player while they're paused |
| `playerReturned` | client → server → others | Shows them again when they resume |
| `playerDisconnected` | server → all | A player left |

</details>

## Tweaking the game

Most of the balance lives in constants at the top of the files, so it's easy to experiment.

| Setting | Where | Default |
| --- | --- | --- |
| Damage per hit | `DAMAGE_PER_HIT` in `server.js` **and** `public/game.js` | `30` |
| Max health | `MAX_HEALTH` in `server.js` **and** `public/game.js` | `100` |
| Respawn time | `RESPAWN_TIME` in `server.js` | `3000` ms |
| Snowballs per magazine | `MAX_SNOWBALLS` in `public/game.js` | `10` |
| Reload time | `RELOAD_TIME` in `public/game.js` | `3000` ms |
| Snowball speed | `SNOWBALL_SPEED` in `public/game.js` | `70` |
| Sprint duration | `MAX_SPRINT_DURATION` in `public/game.js` | `5000` ms |
| Dash cooldown | `DASH_COOLDOWN` in `public/game.js` | `2000` ms |
| Mouse sensitivity | `MOUSE_SENSITIVITY` in `public/game.js` | `0.001` |
| Number of trees | `treeCount` in `server.js` | `500` |

> If you change damage or health, change it in **both** files so the HUD matches what the server does.

## Known limitations

- **Hits are trusted**: clients report their own hits, so a modified client could cheat. That's fine for playing with friends, but not for a public competitive server.
- **One shared arena**: there are no lobbies or rooms, so everyone on a server plays together.
- **Nothing is saved**: kills reset when a player disconnects or the server restarts.
- **Desktop only**: you need a keyboard and mouse, and there are no touch controls.
- **Needs internet the first time**: Three.js, cannon-es and the font load from CDNs.

## Credits

Created by **Ranbir Gill** ([@SpaceOreo37](https://github.com/SpaceOreo37)) as an entry for **[Vibe Jam 2025](https://jam.pieter.com)**.

Built with [Three.js](https://threejs.org/), [cannon-es](https://github.com/pmndrs/cannon-es), [Socket.IO](https://socket.io/) and [Express](https://expressjs.com/).
