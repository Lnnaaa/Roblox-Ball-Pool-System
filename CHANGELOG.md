# Changelog

**Product:** 8-Ball / 9-Ball Pool System for Roblox (Luau)\
**Developer:** [Grimkithh](https://www.roblox.com/users/389011454/profile)\
**Map Demo:** [[Asset] 8 Ball Pool](https://www.roblox.com/games/140430878199823/8-Ball-Pool)\
**Community:** [Grimverse Studio](https://www.roblox.com/communities/413449720/Grimverse-Studio#!/about)

## Current State (audited 13 December 2026)

### Setup
- Plug-and-play auto-loader with an included buyer setup guide.
- Four ready-to-use tables: Mini Compact, Oval Lounge, Classic Oak, and V3.
- Functional parts are separated from visuals, so tables can be reskinned safely.

### Gameplay
- 8-Ball and 9-Ball with WPA/BCA-style rules.
- Solo Practice mode, excluded from leaderboard statistics.
- Configurable turn time limits (default: 60 seconds in duels, 600 seconds in Practice).
- Configurable fouls: wrong ball, no ball hit, no rail, scratch, illegal break, and the 9-Ball three-foul rule with a warning.
- Ball-in-hand, automatic respotting, and optional Call Shot for 8-Ball.

### Physics
- Custom ball movement, friction, rail rebounds, collisions, and trajectory guide.

### Matchmaking and Leaderboard
- Per-table queues with the option to leave at any time.
- Persistent DataStore leaderboard with automatic retries and support for multiple boards.

### Customization
- 55+ cue stick skins and cue ball skins.
- Optional whitelist for access to the skin menu.

### Interface
- Responsive UI for PC and mobile with safe-area support.
- Custom proximity prompts for keyboard, gamepad, and default input.

### Integration and Security
- Hooks for coins, XP, and quests without editing the core source.
- Rate limiting and basic client input validation.
