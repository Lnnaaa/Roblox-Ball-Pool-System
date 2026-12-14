# 🎱 8-Ball / 9-Ball Pool System for Roblox

A plug-and-play billiard system written in Luau, with WPA/BCA-style rules for **8-Ball** and **9-Ball**.

**Map Demo:** [[Asset] 8 Ball Pool](https://www.roblox.com/games/140430878199823/8-Ball-Pool)

**Community:** [Grimverse Studio](https://www.roblox.com/communities/413449720/Grimverse-Studio#!/about)

## Features

- **Plug and play:** an auto-loader moves every module to its runtime location when the server starts.
- **Game modes:** 8-Ball, 9-Ball, and solo Practice.
- **Automatic fouls:** scratch, wrong ball, no ball hit, no rail, illegal break, and the 9-Ball three-foul rule.
- **Optional Call Shot** for competitive 8-Ball.
- **Custom billiard physics:** friction, rail rebounds, ball collisions, and trajectory prediction.
- **Matchmaking:** per-table queues for duels.
- **Persistent leaderboard:** DataStore-backed win rankings that can be shown on multiple boards.
- **55+ cue stick skins** and cue ball customization, with optional access whitelist.
- **Responsive UI** for PC and mobile, including safe-area support and custom proximity prompts.
- **Economy hooks** for coins, XP, or quests without editing the core source.
- **Basic anti-exploit protection:** rate limiting and client input validation.

## Included Tables

| Model | Style |
| --- | --- |
| `PoolTable_MiniCompact` | Compact |
| `PoolTable_OvalLounge` | Lounge / café |
| `PoolTable_ClassicOak` | Classic wood |
| `PoolTableV3` | Newest design |

Each table separates functional parts (`Core`) from visuals (`Design`), so you can reskin it without breaking gameplay.

## Quick Setup

1. Add the asset, including the `PoolLoader` script, to your place in Roblox Studio.
2. Make sure each table model has the `PoolTable` CollectionService tag.
3. To display a leaderboard, add a Part named `PoolLeaderboard` to Workspace. Use its `Face` attribute to choose the display side (default: `Front`).
4. To save statistics while testing in Studio, enable **Game Settings > Security > Enable Studio Access to API Services**.
5. Press **Play**. The loader sets up the system and then removes itself.

Full setup instructions are included with the product.

## Architecture

The system is modular, split into `Server`, `Client`, `Shared`, `Physics`, `Network`, `Config`, and `Utils`. Game rules, fouls, and hooks are configured through `Config`.

## Availability

This repository is for documentation and showcase purposes. The source code is not included.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full list of features and system details.

## License

Proprietary. All rights reserved. See [LICENSE](LICENSE).

## Developer

**lanaakanpro**
