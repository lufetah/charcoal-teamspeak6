# Charcoal for TeamSpeak 6

Charcoal is a neutral dark grey user theme with silver accents, brighter secondary text, and TeamSpeak’s built-in presence and voice indicators.

[Download Charcoal-TeamSpeak6.zip](https://github.com/lufetah/charcoal-teamspeak6/releases/latest/download/Charcoal-TeamSpeak6.zip)

![Charcoal running in the TeamSpeak 6 Appearance settings](preview.png)

## Install on Windows or Linux

1. Open **Settings → Appearance** in TeamSpeak 6. Under **User Theme**, use the folder icon or **Open Extension Directory**.
2. Extract the ZIP and copy the entire `local.teamspeak.charcoal` folder into that directory. The folder should directly contain `package.json`, `charcoal.css`, and `preview.png`.
3. Keep **Stock Theme** set to **Dark**. Turn on **User Theme**, click the circular refresh icon, and select **Charcoal**. Fully quit and reopen TeamSpeak if it does not appear.

Use these default paths if you’re opening the extensions directory manually.

| TeamSpeak 6 installation | Default extensions directory |
| --- | --- |
| Windows | `%APPDATA%\TeamSpeak\Default\extensions` |
| Linux (native) | `~/.config/TeamSpeak/Default/extensions` |
| Linux (Flatpak) | `~/.var/app/com.teamspeak.TeamSpeak/config/TeamSpeak/Default/extensions` |

On Linux, show hidden files in your file manager if you don’t see `.config` or `.var`.

To switch back to the stock theme, turn off **User Theme**.

## License

[MIT](LICENSE)
