# ServerPlugins Plugin Documentation

These pages describe the plugins of the archived [ServerPlugins](../README.md) suite: features, commands and settings. They were written while the project was active and are not updated any more. When a page and the code disagree, the code is right.

## Plugin Index

### Core Infrastructure
- **[ServerAPI](SERVER-API.md)** - Foundational library providing database abstraction, economy, permissions, GUI systems, and utilities for all other plugins
- **[ServerCore](SERVER-CORE.md)** - Essential quality-of-life features including auto-totem, silk spawners, emojis, custom WorldGuard flags, and more

### Essential Commands & Features
- **[ServerCommands](SERVER-COMMANDS.md)** - Comprehensive command suite with homes, warps, teleportation, moderation, admin tools, and dynamic custom commands
- **[ServerBackpacks](SERVER-BACKPACKS.md)** - 6-tier portable storage system with auto-refill and crafting upgrades
- **[ServerDeathBuyback](SERVER-DEATH-BUYBACK.md)** - Death recovery system allowing players to buy back items from deaths

### Advanced Systems
- **[ServerClaim](SERVER-CLAIM.md)** - Comprehensive chunk claiming with profiles, banks, upkeep, levels, nations, warfare, and warps
- **[ServerBridge](SERVER-BRIDGE.md)** - Discord-Minecraft bridge with linking, daily rewards, cross-platform chat, and Redis messaging

### Administration & Moderation
- **[ServerAdmin](SERVER-ADMIN.md)** - Staff tools including vanish, spectator mode, X-ray detection, freeze system, and punishment GUI
- **[ServerFilter](SERVER-FILTER.md)** - Personalized chat filtering with anti-spam, anti-caps, and anti-advertising

### Entertainment & Games
- **[ServerArcade](SERVER-ARCADE.md)** - Casino system with slots, blackjack, crash, coinflip, jackpot, and dice games
- **[ServerParkour](SERVER-PARKOUR.md)** - Infinite procedurally generated parkour with statistics and leaderboards
- **[ServerEvents](SERVER-EVENTS.md)** - Server-wide events and mini-games system

### Economy & Rewards
- **[ServerAFK](SERVER-AFK.md)** - AFK zone rewards system with hologram integration
- **[ServerBounty](SERVER-BOUNTY.md)** - Player bounty system with trophy heads and cross-server sync
- **[ServerKeys](SERVER-KEYS.md)** - Crate key management with mass distribution and statistics

### Map Integration
- **[ServerDynmap](SERVER-DYNMAP.md)** - Dynmap integration for claims. The page is kept, but the code is not in this repository
- **[ServerBlueMap](SERVER-BLUEMAP.md)** - BlueMap integration with POI management

### Utilities
- **[ServerStats](SERVER-STATS.md)** - HTTP REST API for server statistics
- **[ServerNpcs](SERVER-NPCS.md)** - NPC and dialog system with Bedrock support

### Proxy
- **[ServerBridge-Velocity](SERVER-BRIDGE-VELOCITY.md)** - Velocity proxy plugin for cross-server communication

### Modules without a page

`server-items` has its own [guide](../server-items/GUIDE.md). `server-enchants`, `server-mobhealth`, `server-admin-velocity` and `server-resourcepack-velocity` have no page. Their settings are in the default config files of each module.

## Architecture Overview

### Dependency Hierarchy

All 20 Paper plugins depend on **ServerAPI**. ServerBlueMap also needs ServerClaim. The three Velocity plugins do not use ServerAPI. The picture shows the groups:

[![Plugin groups of the archived suite and their shared core ServerAPI](diagrams/architecture.png)](diagrams/architecture.svg)

### Common Patterns

1. **Configuration**: Each plugin has a dedicated config wrapper class
2. **Managers**: Business logic isolated from commands/listeners
3. **Repositories**: Database access layer (when applicable)
4. **GUI System**: Shared GUI framework from ServerAPI
5. **Async Operations**: Database I/O on async threads
6. **Caching**: LRU caches for frequently accessed data

### External Dependencies

- **Vault**: Economy abstraction (used by most plugins)
- **LuckPerms**: Permission provider
- **PlaceholderAPI**: Placeholder expansion
- **ProtocolLib**: Packet manipulation for GUI features
- **WorldGuard**: Region protection and custom flags
- **CombatLogX**: PvP combat detection
- **DecentHolograms**: Holographic displays
- **Redis**: Cross-server communication (via ServerBridge)

## Building Plugins

```bash
# Build all plugins
mvn clean package

# Build specific plugin with dependencies
mvn clean package -pl server-claim -am -DskipTests

# Build only ServerAPI
mvn clean package -pl server-api
```

## Finding your way in a module

1. Start with the page of the plugin in this folder.
2. Read `plugin.yml` for the commands and permissions.
3. Read `schema.sql`, if there is one, for the database tables.
