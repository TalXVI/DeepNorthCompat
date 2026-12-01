# DeepNorthCompat

DeepNorthCompat has been renamed to CrossModCompat. It has all of the same fixes, and your existing worlds and map pins carry over automatically.

This version doesn't include the mod anymore. Instead, it installs CrossModCompat for you, so you can just update and you're done. Update it on the server and all the clients, then restart your game/server.

- **Settings.** Settings are now read from `BepInEx/config/CrossModCompat.cfg`. If you changed anything in the old `DeepNorthCompat.cfg`, set it again in the new file.
- **Diagnostics.** The `/dnc_mark` and `/dnc_report` commands moved to a separate mod called DiagLayer, which uses `/dl_mark` and `/dl_report` instead.
- **Removing DeepNorthCompat.** You can remove DeepNorthCompat from your mod pack after updating, as long as CrossModCompat stays installed.

Get CrossModCompat on Thunderstore at <https://thunderstore.io/c/valheim/p/Talent/CrossModCompat/>.

## Report a problem

To report a bug, open an issue at <https://github.com/TalXVI/CrossModCompat/issues>.
