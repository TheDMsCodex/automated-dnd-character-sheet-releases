# Automated D&D Character Sheet for Obsidian

Build, level and play a D&D 5e character in Obsidian. The beta and its public updates are free. In Community plugins, the display name is **Automated DnD Character Sheet**.

Requires Obsidian 1.15.1 or newer. Use Windows desktop Obsidian and a separate, local vault outside any sync service. Keep a backup. This build is desktop-only; mobile, macOS, Linux and vault sync remain untested. Read `LICENSE.txt` and `THIRD-PARTY-NOTICES.txt` before installing.

## Install from Community plugins

The recommended route for new users is the [Obsidian Community directory](https://community.obsidian.md/plugins/automated-dnd-character-sheet). BRAT is not required.

1. Open **Settings → Community plugins → Browse**.
2. Search for **Automated DnD Character Sheet**, choose **Install** and then **Enable**.
3. Open the plugin's settings and choose **Create character** for a new character, or reopen your existing character notes.
4. For future updates, save your edits, open **Settings → Community plugins**, select **Check for updates**, then select **Update** next to the character sheet when a new version is available.

## Switch from BRAT to Community updates

If you already installed the beta through BRAT, keep the existing installation and its data. You do not need to reinstall or recreate your characters.

1. Save your work and back up the vault, including its configuration and character data folders. Update to **0.40.766** or newer through BRAT first. If you were on 0.40.763 or earlier, complete the [one-time identity upgrade](#one-time-upgrade-from-040763-or-earlier) below before continuing. Reopen an existing character and confirm your settings.
2. Go to **Settings → BRAT → Beta plugin list**. Find `TheDMsCodex/automated-dnd-character-sheet-releases`, click its **X** (Remove this beta plugin), and click **Click once more to confirm removal**. This removes only BRAT's update tracking, not the installed character sheet or its settings. Leave any other repositories you use in BRAT alone.
3. Go to **Settings → Community plugins**. Confirm **Automated DnD Character Sheet** is still installed and enabled. Choose **Check for updates**; when a future release is available, use the normal Obsidian **Update** button. The current version may already be up to date.
4. Reopen your characters. Your saved characters, review ticks, templates and settings should be unchanged. If they are not, stop and keep your backup; do not create replacement character data or delete plugin folders.

Do **not** use the uninstall/trash button under Community plugins for this transition. Keep BRAT installed if you still use it for other plugins. You can use the normal BRAT tracking-list removal even if its graduated-plugin checker does not recognise this beta.

## One-time upgrade from 0.40.763 or earlier

Obsidian's official directory requires a new plugin identifier. The new installation uses `automated-dnd-character-sheet` instead of `native-character-sheet-v2`. Your existing Markdown characters, companion JSON data, review ticks, templates, and saved rules library locations stay where they are. This is an installation change, not a character conversion.

1. Save any open edits. Back up the entire vault, including its configuration folder (`.obsidian` by default) and character data folder. In Settings → Community plugins, **disable** the old Automated D&D Character Sheet. Do not uninstall it or remove its plugin folder or `data.json` yet.
2. If using BRAT, run **Plugins: Check for updates to all beta plugins and UPDATE** (select Latest version if you previously pinned a version). BRAT installs the new identifier in a separate folder. If it has already installed the new version automatically while the old one is enabled, disable the old one first, then enable the new Automated DnD Character Sheet in Community plugins. If using the manual ZIP, follow the manual route below.
3. Enable **Automated DnD Character Sheet**. On first startup it reads and validates the old plugin settings when the new installation has none, then saves a copy under the new ID. If the old plugin is still enabled, the new plugin refuses to start. After disabling the old plugin, toggle the new plugin off and on if a previous enable failed; if it still does not load, save your work and reopen the vault. The plugin does not move or overwrite your characters or change Obsidian's enabled-plugin list.
4. Reopen your existing character notes. Confirm your Notes library, character folder, data folder, settings and review ticks were preserved. You do not need to recreate your characters or refresh rules. Leave the old plugin disabled; after verifying your backup and the new installation, you may uninstall only the disabled old plugin if desired. Never remove character files or both plugin settings folders as part of an update. Custom Obsidian hotkeys for the old plugin's commands may need to be reassigned to the new commands.

If startup reports a settings or conflicting-data-folder error, keep both sets of files and restore the matching settings from your backup rather than creating missing character data. To roll back, disable the new plugin first and enable the old one only after confirming compatibility with your saved schema and backup.

If startup succeeds but the settings differ from your previous installation, stop before opening or creating characters. Disable both installations and back up both plugin folders, including their separate `data.json` files, as well as all character files. Existing new-ID settings take precedence. Compare the saved settings with your backup, particularly the character data folder, character note folder and Notes library. If the new settings are unintended and the old settings are verified, move only the new plugin's `data.json` to a separate backup location while both plugins are disabled. Keep the old settings in place, then enable only the new plugin to retry the migration. Verify the settings before reopening your characters.

## Install with BRAT

Community plugins are recommended for new installations and updates. BRAT remains an optional installation method and can be used to bring an earlier BRAT installation up to date before switching. This release requires Obsidian 1.15.1 or newer, including when installed manually. Upgrade Obsidian before updating the plugin. This release was tested on Windows Obsidian 1.15.1.

1. In your test vault, open **Settings → Community plugins**. Enable community plugins if prompted, then install and enable **BRAT** by TfTHacker.
2. Open **Settings → BRAT → Add beta plugin**, then copy and paste this repository URL:

   ```
   https://github.com/TheDMsCodex/automated-dnd-character-sheet-releases
   ```

3. Select **Latest version** and choose **Add Plugin**. In Community plugins, enable **Automated DnD Character Sheet** if needed.
4. Open the sheet's plugin settings and choose **Create character**. You can start with the built-in 2014 or 2024 options.

For subsequent same-ID updates, save your edits first and run BRAT's **Plugins: Check for updates to all beta plugins and UPDATE** command. If you pinned an earlier beta, edit that BRAT entry and select **Latest version**.

## Install from the ZIP

1. Download the Windows beta ZIP from the [current release's **Assets**](https://github.com/TheDMsCodex/automated-dnd-character-sheet-releases/releases) and extract it. Keep Obsidian closed for the copy.
2. Copy the extracted `automated-dnd-character-sheet` folder into your test vault's `.obsidian/plugins` folder. Create the `plugins` folder if it doesn't exist. The plugin folder should directly contain `manifest.json`, `main.js` and `styles.css`.
3. Reopen the test vault, enable **Automated DnD Character Sheet** under **Settings → Community plugins**, and choose **Create character** in the plugin's settings for a new character or reopen an existing character.

The optional `Homebrew Templates` folder contains blank templates. Keep the blank master templates separate from the **Notes library**. Copy a template to your own rules folder, complete the note, then add that rules folder to the plugin's **Notes library** setting.

## Community and support

Everyone can join [The DM’s Codex Discord](https://discord.gg/Y4yBN3rczc) to ask questions and share feedback.

Tell me what you tried, what you expected and what happened. Please don't send an entire vault or unredacted character files.

[Patreon Supporters and Super Supporters](https://www.patreon.com/c/thedmscodex/membership) also get a private area for direct help, previews and playtesting.
