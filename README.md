# FactoriGOChatBot-companion
A companion mod for the [FactoriGOChatBot](https://github.com/Mattie112/FactoriGOChatBot) that allow for extra things to be send to Discord

- The bot will work without this mod (for chat/join/leave)
- You don't need this mod, a manual edit of the save file is also an option (see https://github.com/Mattie112/FactoriGOChatBot/blob/main/README.md)
- This mod logs additional things, it does not change your gameplay in any way
- Data will be logged into the file `your-factorio-folder/script-output/factorigo-chat-bot/factorigo-chat-bot.log`, this file (or directory) must be accessible to the bot
- In multiplayer only the server writes this file, not the connected players

Extra data supported:
- Research started / finished
- Player deaths
- Rocket launched

## Settings

- `Allowed Forces` (map setting, default: `player`): a comma-separated list of forces that events will be logged for, for example `player, team-2`. If you play with teams you need to add their forces here, otherwise nothing is logged for them.

## Releasing

1. Raise `version` in `info.json` and merge that to `main`.
2. Publish a release on GitHub with the tag `v<version>`, for example `v0.10.1`.

GitHub Actions then builds the zip, attaches it to the release and uploads it to the [mod portal](https://mods.factorio.com/mod/FactoriGOChatBot-companion). A pre-release is not uploaded to the mod portal. Every pull request also gets a zip to test with.

The upload needs an API key with the usage `ModPortal: Upload Mods`, made on https://factorio.com/profile and stored as the repository secret `FACTORIO_API_KEY`. Without it, that step is skipped.
