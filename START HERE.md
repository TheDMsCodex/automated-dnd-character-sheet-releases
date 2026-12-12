# Automated D&D Character Sheet for Obsidian

Build, level and play a D&D 5e character in Obsidian. The beta and its public updates are free.

Use Windows desktop Obsidian and a separate, local vault outside any sync service. Keep a backup. Mobile is untested. Read `LICENSE.txt` and `THIRD-PARTY-NOTICES.txt` before installing.

## Install with BRAT

BRAT 2.2.0 requires Obsidian 1.11.4 or newer. If you're on an older Obsidian version, use the manual ZIP below. The manual route was checked on Windows Obsidian 1.4.16 and 1.15.1.

1. In your test vault, open **Settings → Community plugins**. Enable community plugins if prompted, then install and enable **BRAT** by TfTHacker.
2. Open **Settings → BRAT → Add beta plugin**, then copy and paste this repository URL:

   ```
   https://github.com/TheDMsCodex/automated-dnd-character-sheet-releases
   ```

3. Select **Latest version** (currently **0.40.685**) to install the newest beta. Then choose **Add Plugin**. In Community plugins, enable **Automated D&D Character Sheet** if needed.
4. Open the sheet's plugin settings and choose **Create character**. You can start with the built-in 2014 or 2024 options.

If you already installed with BRAT, save your edits first. Run BRAT's **Plugins: Check for updates to all beta plugins and UPDATE** command. If you pinned an earlier beta, edit that BRAT entry and select **Latest version**.

## Install from the ZIP

1. Download the Windows beta ZIP from the [current release's **Assets**](https://github.com/TheDMsCodex/automated-dnd-character-sheet-releases/releases/tag/0.40.685) and extract it. Keep Obsidian closed for the copy.
2. Copy the extracted `native-character-sheet-v2` folder into your test vault's `.obsidian/plugins` folder. Create the `plugins` folder if it doesn't exist. The plugin folder should directly contain `manifest.json`, `main.js` and `styles.css`.
3. Reopen the test vault, enable **Automated D&D Character Sheet** under **Settings → Community plugins**, and choose **Create character** in the plugin's settings.

The optional `Homebrew Templates` folder contains blank templates. You can keep a copy in your vault to write your own notes and select the folder in the plugin's **Notes library** setting.

## Community and support

Everyone can join [The DM’s Codex Discord](https://discord.gg/Y4yBN3rczc) to ask questions and share feedback.

Tell me what you tried, what you expected and what happened. Please don't send an entire vault or unredacted character files.

[Patreon Supporters and Super Supporters](https://www.patreon.com/c/thedmscodex/membership) also get a private area for direct help, previews and playtesting.
