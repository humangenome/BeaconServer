# Changelog

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
versioning is [SemVer](https://semver.org/).

## [0.3.147] - 2026-12-13

### Changed

- Beacon servers run Subnautica 2's December hotfixes.

## [0.3.146] - 2026-12-01

### Changed

- Beacon servers run Subnautica 2's Tar Trek update.

### Known issue

- If you drop out and join again right away, the server may not know you yet. Wait two minutes, then join again. A fix is coming.

## [0.3.145] - 2026-11-26

### Changed

- Server list queries now ask for Valve's standard challenge first, and each address gets a limited number of replies a second.
- Only automatic backups are removed to make room. They now share up to 512 MB, or less on a nearly full drive, with no limit on how many. Backups you make or upload never count toward it. A new backup is refused if it would leave less than 2 GB free on the drive.

### Fixed

- World backups you make or upload are no longer deleted after 30 days. Neither are the copies made before a restore, or any backup you already have.

## [0.3.144] - 2026-11-20

### Changed

- A world zip with no world in it, or one that would unpack past the server's limits or nearly fill its disk, is now refused before the server stops, so the world keeps running.
- The server now keeps at most the newest 20 snapshots, up to 4 GB in all (still none older than 30 days). MaxSnapshotsKept and MaxSnapshotBytes in appsettings.json change that.
- BeaconServer now logs each login block on RCON or the HTTP API, with the address's last part hidden.

## [0.3.143] - 2026-11-17

### Added

- RCON `save world` saves the world now and answers once the save is on disk, for example `world saved in 1.4 s`. `save status` tells you when the world was last saved.
- When BeaconServer stops the game, it saves the world first. A stop used to keep only the game's last autosave.
- The live map's player list says which way each player is looking, for map tools that draw an arrow. It needs players on this version of the app.

## [0.3.142] - 2026-11-14

### Fixed

- Server backups now skip linked folders, so a backup only holds files from the server's own save folder. If you host your own server, update to 0.3.142.

## [0.3.141] - 2026-11-09

### Changed

- No server changes. This version keeps the server in step with Beacon 0.3.141.

## [0.3.140] - 2026-11-08

### Changed

- The server checks with Steam that each joining player is who they say they are, and refuses a join it cannot confirm. Players on the Epic or Xbox copy can join only servers that have a join password.

## [0.3.139] - 2026-11-05

### Fixed

- A new player could be pulled out of the deep-sea start too early and end up with oxygen stuck at zero that never refilled. That no longer happens, and a player it already happened to is fixed the next time they join.

## [0.3.138] - 2026-11-04

### Fixed

- Two players with the same name both show in the player list.
- Chat no longer refuses a player, or posts under the wrong name, after a connection that never logged in.
- A server whose game has stopped no longer lists its last players as online.
- Source query and RCON keep answering after a network error.
- The game reconnects to BeaconServer after BeaconServer restarts.
- Self-hosted: automatic world backups no longer stop after about 10 hours.
- Self-hosted: restarting BeaconServer no longer starts a second copy of the game on the same world.

### Changed

- Five wrong admin passwords turn an address away for a minute, doubling up to 15 minutes, on RCON and the admin API.
- The server runs on .NET 10.

## [0.3.137] - 2026-10-27

### Fixed

- The server's plugin log is one file per server, records only changes, and stops growing past 5 MB.
- Crew Progress keeps every player's list on busy servers.

### Removed

- An unused networking library and an unused client mod.

## [0.3.136] - 2026-10-24

### Changed

- Chat history and the live map are now for the players on the server. Anyone else is refused unless the server owner makes the map public (`Beacon:Map:Public`) or hands out the map key (`Beacon:Map:AccessKey`). Chat lines and map dots can only come from a connected player, under their in-game name.
- World uploads are checked before the server reads them, so an unsigned upload is refused after its first kilobyte instead of filling the disk.
- `/api/v1/health` adds `chat_gate`: it reads `no_connections_seen` when players are on but the server has read no game connections for 10 minutes, so a game update that changes the game's log can be spotted.

### Fixed

- A server could freeze a few seconds after a player left: the server mods could read a game object the engine had just cleaned up, which crashed the game in a way that left it running but stuck. They now check the object before reading anything from it.
- The player count and player list no longer include the server's own hidden host on machines whose Windows name ends up in that host's name.
- The live map clears players when the server stops answering and says "Server offline"; an empty server shows "No one online".
- The RCON `players` reply lists each player with their time on the server, instead of only a count.
- A player whose game crashed can get back onto a full server after a minute instead of five: the server now lets go of a silent connection after 60 seconds once the player is in the world. Players still loading the world keep 5 minutes.

## [0.3.135] - 2026-10-18

### Fixed

- The world no longer stutters every few seconds while players are connected. The server mods searched the game's whole object list about 75 times every 5 seconds; they now keep what they find and look again only when something changes, such as a player joining or leaving or the map loading.
- The server mods now do all of their game work on the game thread. Some of it ran on a background thread, where it could change the game's data at the same moment as the game itself, a likely cause of the crashes some servers had with players connected.

## [0.3.134] - 2026-10-15

### Changed

- No server changes. This version keeps the server in step with Beacon 0.3.134, which adds a separate Nexus Mods installer for the app.

## [0.3.133] - 2026-10-14

### Fixed

- A self-hosted server now starts in the world. It opened the game's main-menu map instead, so every player who joined was sent back to the main menu. On a first start with an empty `SnUserDir` the server creates a new world.

## [0.3.132] - 2026-10-13

### Fixed

- A restore no longer turns automatic snapshots on when `SnapshotsEnabled` is `false`.
- An imported save whose world is in another slot (for example `savegame_2.sav`) now loads as the server's world instead of a new one: after the swap the newest slot becomes `savegame_0.sav`, the slot the server loads.

### Changed

- Restore and import are refused with HTTP 409 when BeaconServer does not start the game itself (`SnInstallRoot` and `SnExecutablePath` both empty), because nothing would start the game again after the swap. `/api/v1/health` reports this as `world_restore`, and the Beacon app shows its restore and import controls only when it is `true`.
- SQLite and System.Text.Json updated to versions with no known security advisories.

## [0.3.131] - 2026-10-13

### Fixed

- Worlds saved before Subnautica 2's Buddy System hotfixes load again on the current game build. The game now expects a newer world-file version and upgrades old worlds from its own save menu, which a dedicated server never shows, so an old world failed to load and saving stayed off. BeaconServer now makes the same upgrade before it starts the game, only when the installed game is that build or newer, and copies the original files once to `SaveGames-before-v29` next to `SaveGames`.

## [0.3.130] - 2026-10-12

### Changed

- Versions 0.3.128 and 0.3.129 were not released here. Their server changes (spreading out the periodic world checks so they no longer land in the same frame) are included in this bundle.

### Fixed

- The release carries the full server bundle again (`Beacon-Server-Windows-x64-v0.3.130.zip`). Versions 0.3.127 to 0.3.129 were published without it.
- When the game process stops on a password-protected server, the log now says the game's connection was lost and repeats that every 10 minutes. It used to report that the plugin had never loaded, every few seconds, until the server was started again.
- Join passwords are masked in the copy of the game log BeaconServer writes, so a log shared for help no longer shows the server password.
- Players whose name contains a space are matched to their account in the player list and leave the list when they disconnect.

## [0.3.127] - 2026-08-01

### Fixed

- Diving deep no longer gets a player teleported back to the escape pod. The
  deep-start recovery treated anyone below 400 m as stranded at the start of the
  game, so on a world that had been played for a while it kept pulling divers
  back to the surface. It now only lifts a player who genuinely spawned at the
  deep start and could not get out, and it does that once.
- Riding a creature no longer confuses that recovery. The mount was being treated
  as a player and moved along with the rider.
- The server no longer freezes while the recovery runs. A pass with nobody to
  rescue does no work at all, and the work it does do is spread over several
  frames instead of blocking one.

### Added

- The server records whether save-handle protection resolved on the current game
  build, so a host can check it per server.

## [0.3.126] - 2026-07-30

### Changed

- Rebuild of the v0.3.125 server bundle with no functional change. The binaries no
  longer carry the build machine's directory layout or a debug link back to where they
  were compiled, and the build now fails if either comes back.
- The bundled server mod's comments no longer name an internal hosting-side function.
  The mod ships as readable source, so its comments are part of what this release
  publishes; behaviour is unchanged.

## [0.3.125] - 2026-07-27

### Fixed

- Subnautica 2 no longer closes itself with "The game was not started via the
  platform launcher" on hosts that have a Steam client available. The server now
  writes `steam_appid.txt` next to the game executable and passes the same
  application id to the game through the environment, which is what Steam itself
  supplies when it starts a game.
- When the game does close itself over that check, the server says so in one line
  and stops relaunching instead of boot-looping.
- Haul chassis and Cicada debris deconstruct now resolve to their recipes, so both
  tadpole chassis appear in the blueprint list and the Vehicle Fabricator.

### Changed

- Source synced to Beacon 0.3.125. The 0.3.122–0.3.124 tags on this repo all
  pointed at the 0.3.122 source snapshot; this release closes that gap.

## [0.3.124] - 2026-07-27

### Fixed

- Scout Ray chassis progression now follows its scanned recipe correctly on hosted
  worlds.

## [0.3.123] - 2026-07-22

### Changed

- No server-side changes. Released alongside launcher update-handling fixes.

## [0.3.122] - 2026-07-08

### Synced to current source

- Source caught up to Beacon 0.3.122 (this repo was previously synced at
  0.3.102).
- Config now loads from next to `BeaconServer.exe` regardless of the working
  directory the server is started from, so an edited `appsettings.json` is
  always honored (fixes #9).
- Server performance: the generated `Engine.ini` caps the headless host at
  `t.MaxFPS=30` (real frame deltas — no fixed timestep, no time dilation) and
  raises net connection timeouts to 300s for slow-loading clients.
- The UE4SS server settings patcher now re-asserts the keys the server stack
  depends on (`bUseUObjectArrayCache`, `HookProcessInternal`,
  `HookProcessLocalScriptFunction`, `HookEngineTick`), healing a client-profile
  settings file back to server semantics.
- Generated listen-host player names (`server-<hex>`, `ns<digits>-<hex>`,
  `WIN-*`) are detected more precisely so they stay out of player lists without
  ever filtering real player names.
- Command-queue file writes use unique temp names with retry, fixing rare
  file-in-use races on busy hosts.

### Fixed

- `dotnet restore` no longer fails with security-advisory errors
  (NU1902/NU1903): MessagePack updated to 3.1.7. This had broken the automated
  release builds after 0.3.120.

## [0.3.102] - 2026-06-10

### Synced to current source

- Source caught up to Beacon 0.3.102 (this repo had been frozen at the 0.3.42
  snapshot). Adds in-game chat, the mod manifest + auto-install flow, the live
  web map (`/map/` plus the position and state endpoints), the `say` /
  `announce` / `motd` RCON commands and mod slash-command dispatch, the A2S
  player list, snapshot + restore over the HTTP API, and `BeaconAuthPassword`
  join auth.
- Build and 86 tests pass on this source.

### Self-host runtime note

- The release zip is now self-contained — it bundles the in-game runtime (the
  `ue4ss\` mods plus the native `Beacon.dll`) with the MIT-licensed supervisor,
  so a downloaded server is playable as-is. Building from this source yields the
  supervisor only. This supersedes the 0.3.42 note that pointed self-hosters at
  the umbrella release page.

## [0.3.42] - 2026-05-20

### Current production source

- Synced BeaconServer source to the server binary shipped in Beacon 0.3.42.
- Added current save-slot normalization, roster file watching, password-gated
  heartbeat enforcement, configurable player count, and snapshot toggle code.
- Clarified that the server-only zip contains MIT BeaconServer binaries only;
  playable self-host installs should use the full Beacon bundle from the
  umbrella Beacon release page.

## [0.2.3] - 2026-05-17

### Initial open-source release

BeaconServer is now developed in this public repository under MIT. Prior version
history of the broader Beacon project lived in a private repo; this changelog
starts fresh from the first public release.

### Current state (v0.2.3)

- Subnautica 2 process supervisor with crash-recovery and graceful shutdown
- Named-pipe IPC channel to the in-game UE4SS plugin (length-prefixed +
  HMAC-SHA256 authenticated frames)
- Save snapshot orchestrator with on-disk atomic restore (rename-based; rollback
  on extract failure; zip validation rejects obvious wrong-folder uploads)
- Source A2S query responder (Goldsource-compatible) on `gameplay port + 2`
- Source RCON listener on `gameplay port + 3`
- HMAC-signed HTTP admin API on `gameplay port + 4`:
  - `GET /api/v1/health` (public)
  - `GET /api/v1/players` (public — Source A2S info as JSON)
  - `GET /api/v1/info` (HMAC-auth)
  - `GET /api/v1/snapshots`, `GET /api/v1/snapshots/{id}/download` (HMAC-auth)
  - `POST /api/v1/snapshots`, `POST /api/v1/snapshots/{id}/restore`,
    `POST /api/v1/snapshots/import-restore` (HMAC-auth)
- 5-minute replay window with anti-replay tracking
- Streaming body upload to temp file with inline SHA256 (large uploads don't
  triple-allocate)
- HTTP listener self-recovers after transient failures with 5-second backoff
- 27 tests across `Beacon.Protocol.Tests`, `BeaconServer.Tests`, and
  `Beacon.Integration.Tests`
