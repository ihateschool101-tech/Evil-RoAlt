# RoALT: Pick Install, Chat + Macros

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

**Macros** (Macros button, bottom-left)
- **F7** records keys and mouse clicks; press it again to stop, then save the recording.
- **F6** plays or stops the chosen macro while Roblox is focused.
- Set how many times it plays (`0` = until stopped).
- Auto clicker and key repeat, with a minimum interval of 50 ms.
- **Take turns on all alts:** runs the macro in each open Roblox window, one after another.
- Stops if you click into another app.

Many games ban macros. Check a game's rules first; identical inputs across accounts can get all of them flagged.

## What RoALT already had

- Multiple accounts with encrypted sign-in storage
- Running several Roblox clients at once
- Joining games, private servers and friends
- Server browser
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
- An official RoALT update will probably remove these additions.

## Build

1. The repo needs `roalt-pick-install.patch` and `.github/workflows/build.yml`.
2. For chat, run `chat-setup.sql` in Supabase, turn on anonymous sign-ins, and set `VITE_CHAT_URL` and `VITE_CHAT_KEY` in `build.yml`. Never use the secret key.
3. Go to **Actions → Build RoALT → Run workflow**.
4. Download `roalt-patched` and run `roalt.exe`.

The build uses the newest RoALT source, so a future RoALT change could stop the patch from applying.

## Moderating chat
