# Automated D&D Character Sheet for Obsidian

Build, level and play a D&D 5e character in Obsidian. The beta and its public updates are free.

Use Windows desktop Obsidian and a separate, local vault outside any sync service. Keep a backup. This build is desktop-only; mobile, macOS, Linux and vault sync remain untested. Read `LICENSE.txt` and `THIRD-PARTY-NOTICES.txt` before installing.

## Install from Community plugins (when listed)

When Automated D&D Character Sheet appears in the Community plugins directory:

1. Open **Settings → Community plugins → Browse**.
2. Search for **Automated D&D Character Sheet**, choose **Install** and then **Enable**.
3. Open its settings and choose **Create character**.

If switching from BRAT, back up the vault first and remove this repository from BRAT's update tracking without uninstalling the sheet. Keep the existing plugin folder and companion character data. Use Obsidian's normal Community plugins update controls once the listing is available. Until then, use BRAT or the manual ZIP below.

## Install with BRAT

BRAT 2.2.0 requires Obsidian 1.11.4 or newer. If you're on an older Obsidian version, use the manual ZIP below. This candidate was checked on Windows Obsidian 1.15.1. A previous beta was also tested using the manual route on Obsidian 1.4.16.

1. In your test vault, open **Settings → Community plugins**. Enable community plugins if prompted, then install and enable **BRAT** by TfTHacker.
2. Open **Settings → BRAT → Add beta plugin**, then copy and paste this repository URL:

   ```
   https://github.com/TheDMsCodex/automated-dnd-character-sheet-releases
   ```

3. Select **Latest version** to install the newest published beta. Then choose **Add Plugin**. In Community plugins, enable **Automated D&D Character Sheet** if needed.
4. Open the sheet's plugin settings and choose **Create character**. You can start with the built-in 2014 or 2024 options.

If you already installed with BRAT, save your edits first. Run BRAT's **Plugins: Check for updates to all beta plugins and UPDATE** command. If you pinned an earlier beta, edit that BRAT entry and select **Latest version**.

## Install from the ZIP

1. Download the Windows beta ZIP from the [current release's **Assets**](https://github.com/TheDMsCodex/automated-dnd-character-sheet-releases/releases) and extract it. Keep Obsidian closed for the copy.
2. Copy the extracted `native-character-sheet-v2` folder into your test vault's `.obsidian/plugins` folder. Create the `plugins` folder if it doesn't exist. The plugin folder should directly contain `manifest.json`, `main.js` and `styles.css`.
3. Reopen the test vault, enable **Automated D&D Character Sheet** under **Settings → Community plugins**, and choose **Create character** in the plugin's settings.

The optional `Homebrew Templates` folder contains blank templates. Keep the blank master templates separate from the **Notes library**. Copy a template to your own rules folder, complete the note, then add that rules folder to the plugin's **Notes library** setting.

## Community and support

Everyone can join [The DM’s Codex Discord](https://discord.gg/Y4yBN3rczc) to ask questions and share feedback.

Tell me what you tried, what you expected and what happened. Please don't send an entire vault or unredacted character files.

[Patreon Supporters and Super Supporters](https://www.patreon.com/c/thedmscodex/membership) also get a private area for direct help, previews and playtesting.
