A fork of [chayleaf/NeuroShogun](https://github.com/chayleaf/NeuroShogun) (a Neuro SDK integration for Shogun Showdown),
reviewed line by line and with these fixes:

- **Only registered actions run.** The game registers an action only while it's valid (a tile not yet played this
  update, the shop's go button active, no cutscene...), but it ran any action the server named. Now an action that
  isn't registered right then is refused, so those checks hold when it arrives.
- **Camp asks for a choice:** starting a new game is a requested action there, so an AI that only acts when asked
  (not on its own, like Neuro) doesn't wait at camp forever.
- **Day 0 or below** is refused when starting a new game (only the upper limit was checked).
- **Big messages** from the server (over 64 KB) are dropped instead of read whole, and the build always has tail calls
  on (`<Tailcalls>`), so the JSON parser can't overflow the stack and crash the game.
- **The server's address** comes from `NEURO_SDK_WS_URL`, or else from the plugin's config file
  (`BepInEx/config/org.pavluk.neuroshogun.cfg`, `WebSocketUrl`, default `ws://localhost:3337/game`), so a game
  started from Steam connects without the variable. With no valid address the plugin patches nothing and stays off,
  instead of breaking combat.
- **Packages from one known feed each** (`nuget.config`), and FSharp.Core pinned to Microsoft's signed 10.0.115 from
  nuget.org, since it ships into the game.
- **Server commands it doesn't use** (a server's `startup` reply, `speech_finished`, `reregister_all`...) are skipped
  quietly, as the API asks, instead of logging an error for each.
- **A quieter log:** every message both ways and the patch traces go to BepInEx's Debug level (off by default), and
  while the server is down only the first failed connection is logged as an error, not one every 3 seconds.

## Installation

1. install [BepInEx 5](https://github.com/BepInEx/BepInEx) (the `win_x64` zip, unpacked into the game's folder)
2. copy `Assembly-CSharp.dll` from the game's `ShogunShowdown_Data/Managed` to `lib`
3. `dotnet build -c Release` (requires .NET SDK 9+)
4. copy `bin/Release/netstandard2.1/FSharp.Core.dll` to `BepInEx/core`
5. copy `bin/Release/netstandard2.1/NeuroShogun.dll` to `BepInEx/plugins`
6. launch the game once (it makes `BepInEx/config/BepInEx.cfg`), close it, and set `HideManagerGameObject = true`
   there. The game removes BepInEx's object when it loads a scene, which stops the mod's per-frame update: it would
   still describe the game but never offer the AI a move.

To see why no moves are offered, set `LogLevels = All` under `[Logging.Disk]` in that file: the log then has every
message both ways, and an `Actions gate:` line whenever what the moves wait on changes (the room, its mode, whether
combat is on). It's large; set it back when you're done.

The mod plays the game for the AI: it skips the tutorial, the title screen and the ending cutscene, continues past
game over and the credits, and in the camp the AI can spend your skulls on unlocks. Back up your save
(`%USERPROFILE%\AppData\LocalLow\Roboatino\ShogunShowdown`) first.
