# Pickleball 3D

[![CI](https://github.com/tdtruongg/pickleball-pick-me-up/actions/workflows/ci.yml/badge.svg)](https://github.com/tdtruongg/pickleball-pick-me-up/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6)
![Three.js](https://img.shields.io/badge/Three.js-WebGL-black)
![Vite](https://img.shields.io/badge/Vite-6-646CFF)

A browser-based 3D pickleball game to play with friends on desktop and mobile. This is a side project where I practise real-time systems: deterministic physics, game-loop architecture and (next) server-authoritative multiplayer.

**Status:** Phase 1 is done: an offline prototype against a bot, with ball physics, shots and a HUD. Phase 4 will add online 1v1/2v2 rooms with Colyseus.

## Highlights

- **Deterministic ball physics written from scratch** (`shared/`): gravity, drag, bounce, net collision and shot types (drive, dink, lob, smash), with no dependency on the renderer, so the same code can run on the server.
- **Game logic separated from rendering**: `shared/` holds constants, physics, the world step and the bot; `client/` holds only Three.js rendering, input, audio and HUD.
- **Unit-tested core**: Vitest tests for physics and the world step, plus strict TypeScript type-checking for both packages.
- Court dimensions and rules follow official pickleball (20 × 44 ft court, 7 ft kitchen, two-bounce rule, rally scoring to 11).

## Getting started

Requires Node.js 20+.

```bash
npm run setup      # install root (tests) and client packages
npm run dev        # http://localhost:5173 (also reachable from other devices on the LAN)
```

| Command | Purpose |
|---|---|
| `npm run dev` | Dev server with hot reload |
| `npm test` | Unit tests for `shared/` (Vitest) |
| `npm run typecheck` | Type-check `shared/` and `client/` |
| `npm run build` | Production build into `client/dist` |

## Structure

```text
client/   Three.js game: rendering, input, audio, HUD
shared/   constants, ball physics, shots, world step, bot (no Three.js dependency)
docs/     project context and per-phase notes (Vietnamese)
server/   (phase 4) Colyseus room server
```

## Roadmap

- [x] Phase 1: offline prototype (physics, shots, bot, HUD)
- [ ] Phase 2: full rules engine (serve, kitchen, two-bounce, scoring)
- [ ] Phase 3: characters, animation, mobile controls
- [ ] Phase 4: online rooms with Colyseus (30 Hz server tick, client prediction + interpolation)
