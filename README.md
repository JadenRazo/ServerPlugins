# ServerPlugins

> **Status: archived.** This plugin suite is no longer developed or supported. The code stays public for reading. There are no releases to download, and nothing here is a running server.

ServerPlugins is a set of 24 Minecraft plugins for a network of Paper servers behind a Velocity proxy. Twenty of them share one core plugin for the database, money, permissions and menus, and a Redis bridge connects the servers with each other and with Discord.

[![Archived plugin suite: three plugins on the Velocity proxy, and twenty plugins on Paper game servers in the groups gameplay, economy and games, staff and world, and bridge. All twenty depend on ServerAPI, which uses Vault, LuckPerms, ProtocolLib and one database. The bridge and the proxy use Redis, and a separate Discord bot reads it.](https://cdn.jsdelivr.net/gh/JadenRazo/ServerPlugins@f662d6889d7a85587be1d938acf8ad831cdbc522/docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

## At a glance

- 24 Maven modules in Java 21: one core, 20 plugins for Paper 1.21.4 or newer, and 3 for the Velocity proxy.
- One shared database connection. H2 works without any setup, and SQLite and MariaDB are supported too.
- Chat, joins, server switches and Discord rewards travel through Redis.
- `mvn verify` runs Checkstyle, SpotBugs, PMD, Spotless, JaCoCo and an OWASP dependency check. There is no CI workflow, and 19 test classes are switched off in `pom.xml`.

## Modules

| Group | Module | What it does |
|---|---|---|
| Core | `server-api` | Database (H2, SQLite, MariaDB), Vault and LuckPerms access, menus, messages, gems currency |
| Gameplay | `server-core` | Auto-totem, silk spawners, emojis, own WorldGuard flags |
| | `server-commands` | Homes, warps, teleports, moderation, admin menus |
| | `server-claim` | Land claims by chunk with rising prices, nations, wars, banks and upkeep. The largest module |
| | `server-backpacks` | Portable storage in 6 sizes, with refill and crafting upgrades |
| | `server-death-buyback` | Buy back the items lost at death |
| | `server-items` | Custom items, blocks and furniture |
| | `server-enchants` | Custom enchantments with small games |
| | `server-mobhealth` | Shows the health of mobs |
| Economy and games | `server-arcade` | Slots, blackjack, crash, coinflip, jackpot, dice and baccarat with in-game money |
| | `server-parkour` | Endless generated parkour with leaderboards |
| | `server-events` | Drop parties, dragon fights, math and spelling contests |
| | `server-bounty` | Bounties on players, with trophy heads |
| | `server-keys` | Hands out crate keys and counts them |
| | `server-afk` | Rewards in AFK zones, with holograms |
| Staff and world | `server-admin` | Vanish, spectating, X-ray detection, freeze, punishment menu |
| | `server-filter` | Chat filter against spam, capitals and adverts |
| | `server-npcs` | Characters with dialogs, also for Bedrock players |
| | `server-bluemap` | Claims and points of interest on a BlueMap web map |
| | `server-stats` | Player statistics over an HTTP API |
| Bridge | `server-bridge` | Chat, account links and rewards between the servers and Discord, through Redis |
| Velocity proxy | `server-bridge-velocity` | Reports joins, server switches and player counts to Redis |
| | `server-admin-velocity` | Network bans and a check for second accounts |
| | `server-resourcepack-velocity` | Sends the resource pack to players |

A few plugins need more than ServerAPI: `server-bluemap` needs `server-claim` and BlueMap, and `server-bridge` and `server-death-buyback` need Vault. The proxy plugins do not use ServerAPI.

## How a chat message travels

[![Archived chat flow: a message passes the mute check of ServerCommands and the filter of ServerFilter, then ServerBridge publishes it to Redis. Other servers show it with the server name, the same server ignores its copy, and a separate Discord bot reads its own channel. Messages from Discord come back through Redis to every server.](https://cdn.jsdelivr.net/gh/JadenRazo/ServerPlugins@f662d6889d7a85587be1d938acf8ad831cdbc522/docs/diagrams/chat-flow.png)](docs/diagrams/chat-flow.svg)

1. A player writes on one Paper server. `server-commands` stops the message if the player is muted.
2. `server-filter` stops spam and adverts and turns messages with too many capitals into small letters.
3. `server-bridge` listens last, so it sees only messages that are still allowed. It publishes each one twice to Redis: for the other servers and for Discord.
4. Every server hears the message. The server where it was written ignores its own copy, the others show it with the server name in front.
5. Messages from Discord use a third channel and appear on every server.

The Discord bot is a separate program and is not in this repository. If Redis cannot be reached when a server starts, the bridge stays off and normal chat still works.

## Build

You need Java 21 and Maven 3.9 or newer.

```bash
# Build all plugins
mvn clean package -DskipTests

# Build one plugin with the modules it needs
mvn clean package -pl server-claim -am -DskipTests

# Run the tests that are switched on
mvn clean test

# Check or fix the code format
mvn spotless:check
mvn spotless:apply
```

Each JAR lands in the `target/` folder of its module.

## Install

1. Copy the ServerAPI JAR and the plugins you want into the `plugins/` folder of a Paper server. Proxy plugins go into the `plugins/` folder of Velocity.
2. Add Vault for the money features. LuckPerms, ProtocolLib, WorldGuard and PlaceholderAPI are optional.
3. Start the server once, so that it writes the default settings.

### Database

The plugins on a Paper server share the connection of ServerAPI, which uses an H2 file by default. To use MariaDB, set this in `plugins/ServerAPI/config.yml`:

```yaml
database:
  type: MARIADB
  host: localhost
  port: 3306
  database: my_database
  username: db_user
  password: your_password
```

- Use `MARIADB`. The `MYSQL` type and the nested `mysql:` block in the default file are not used by the code.
- `server-bridge`, `server-admin-velocity` and the punishment history of `server-commands` open their own MariaDB connection, set in their own config files.
- `server-bridge` and `server-admin-velocity` can read their passwords from environment variables, written as `${DB_PASSWORD}` in the config. `.env.example` shows example names.

## Known limits

These come from reading the code when the project was archived. Nothing was run again.

- **Bridge name:** the plugin is called `ServerBridge`, but `server-events`, `server-bounty`, `server-death-buyback` and the moderation notices of `server-commands` look for `server-bridge`. Their Discord notices do not connect.
- **Proxy mutes:** `server-admin-velocity` has a mute check, but no code fills its list. Mutes work through the plugins on the game servers.
- **Redis must be private:** the bridge accepts money changes and console commands from Redis. Anyone who can write to it controls the servers. Text from Discord is shown without escaping format tags.
- **Roulette** exists as a class in `server-arcade`, but no command or menu starts it.

## Documentation

Most plugins have a page with commands and settings in [docs/](docs/README.md).

## License

[GNU General Public License v3.0](LICENSE)
