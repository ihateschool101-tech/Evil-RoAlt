# EvilRoAlt

A modified build of [RoALT](https://github.com/inspectsoftware/RoALT) (MIT license), a Roblox account manager and multi-client launcher. This is an unofficial version.

## What we added

**Choose your Roblox** (Settings, Roblox client card)
- **Pick:** choose a `RobloxPlayerBeta.exe` or a bootstrapper such as Fishstrap.
- **Auto:** let RoALT decide again.
- **Open folder:** show the current Roblox file in Explorer.
- **Labels:** your choice shows as "Picked by you", or "Picked version is not the latest" if it's an older version folder.
- **Fallback:** if a launch returns an error while you have a pick, a "Use Auto" popup appears.

**Global chat** (Chat button, bottom-right)
- Public chat for everyone using this build.
- Text only, no links, 150 characters, one message every 5 seconds.
- Hide a user for your current session, or report a message (3 reports hide it).
- Only the newest 100 messages are kept.
- Checks for new messages every 15 seconds, only while chat is open and visible.

Never share passwords, cookies or personal info in chat.

**Macros** (More tools, Macros)
- **F7** records keys and mouse clicks; press it again to stop, then save the recording.
- **F6** plays or stops the chosen macro while Roblox is focused.
- Set how many times it plays (`0` = until stopped).
- Auto clicker and key repeat, with a minimum interval of 50 ms.
- **Take turns on all alts:** runs the macro in each open Roblox window, one after another.
- Stops if you click into another app.
- Optional random extra delay for clicks and key presses.

Many games ban macros. Check a game's rules first; identical inputs across accounts can get all of them flagged.

**From user suggestions**
- "Restart clients every (minutes)" in Settings, 10 to 720 minutes.
- Launch delay can be up to 600 seconds.
- Option on Accounts to add warned or banned accounts to a "Flagged" group.
- "Reset all characters" macro (Esc, R, Enter in each Roblox window).

**Toolbox** (More tools, Toolbox)
- **Quick launch:** launch random accounts from a group, join a random server, or "Surprise me" with a random favorite.
- **Checkup:** see which accounts need signing in, are warned, or haven't been played; copy usernames, IDs, profile links or a CSV.
- **Daily:** a per-account checklist that resets at midnight.
- **Timers:** named countdowns that ring on any page.
- **Extras:** notepad and Robux tax calculator.

**More macro tools**
- Rename, duplicate, speed (0.5x to 3x), pause between rounds, and hold-key macros.
- Copy a macro to share it, or import one. Only import macros from people you trust.

**More chat tools**
- Click a name to mention them; messages that mention you are highlighted.
- Emoji buttons, muted words, and hidden users stay hidden until you show them again.

**Other changes**
- Your accounts show their username instead of display name (a nickname you set still wins).
- Installs with `install.exe`.
- Official RoALT updates are turned off.

## What RoALT already had

- Multiple accounts with encrypted sign-in storage
- Running several Roblox clients at once
- Joining games, private servers and friends
- Server browser
- Capacity benchmark and game rules (profiles per game)
- Auto-rejoin and restart
- Client monitor and performance settings
- Server region on the Aerozine launch card
- MCP support for AI apps

See the original project for the full list.

## Limits

- A pick applies to all accounts.
- Old Roblox versions may refuse to join games.
- The outdated warning doesn't check bootstrappers.
- The fallback doesn't catch crashes after Roblox opens, or errors partway through a multi-account launch.
- The chat link filter and bans can be got around.
- Macros don't record mouse movement or camera drags, and alts take turns rather than moving at once.
- Recordings hold up to 5,000 inputs.
- Windows Defender may flag an unsigned app that records and sends input.
- New RoALT features need the patch to be updated.
