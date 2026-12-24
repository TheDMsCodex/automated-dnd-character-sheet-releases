# Automated D&D Character Sheet for Obsidian — FAQ

## Getting started

### What does the plugin do?

It lets you build, level up, and play a D&D 5e character in your Obsidian vault. It helps manage abilities, proficiencies, equipment, spells, rolls, resources, and ongoing effects. It’s a character sheet, not a virtual tabletop or encounter manager.

### Is it free? Do I need Patreon?

The Windows beta and its public updates are free. You don’t need Patreon to use the sheet or join the Discord community.

### What platforms have been tested?

The beta is desktop-only and requires Obsidian 1.15.1 or newer from version 0.40.766. Windows desktop Obsidian 1.15.1 and local, non-synced vaults have been tested. Mobile installation is disabled; macOS, Linux and vault sync are untested. Start in a separate test vault and keep a backup.

### How do I install or update it?

Open **Settings → Community plugins → Browse**, search for [Automated DnD Character Sheet](https://community.obsidian.md/plugins/automated-dnd-character-sheet), then choose **Install** and **Enable**. For future updates, save your work, open **Settings → Community plugins → Check for updates**, then select **Update** for the character sheet if one is available. See the [setup guide](START%20HERE.md).

There’s also a manual ZIP on the [release page](https://github.com/TheDMsCodex/automated-dnd-character-sheet-releases/releases). Follow the manual update instructions so you replace the plugin files, not your character data.

### I installed through BRAT. Do I need to reinstall?

No. Save your work and back up your vault first. Update through BRAT to 0.40.766 or newer and verify your characters and settings. If you're on 0.40.763 or earlier, follow the [one-time identity upgrade](START%20HERE.md#one-time-upgrade-from-040763-or-earlier) first. In **Settings → BRAT → Beta plugin list**, click the **X** next to `TheDMsCodex/automated-dnd-character-sheet-releases` and click once more to confirm removal from tracking. Do not uninstall the character sheet. It remains installed and enabled with your existing data. Use Obsidian's normal Community plugins update check from now on. See the [step-by-step BRAT transition guide](START%20HERE.md#switch-from-brat-to-community-updates).

### Why are there two character sheet plugins after updating?

The official directory requires the new ID `automated-dnd-character-sheet`; older beta releases use `native-character-sheet-v2`. Save and back up your vault, disable the old **Automated D&D Character Sheet**, and enable **Automated DnD Character Sheet**. Keep the old disabled plugin folder and settings until you have verified your characters. The new installation copies the validated old settings on first startup if it has none yet. The sheet does not move character data, so reopen your existing notes rather than creating characters again. See the [one-time upgrade instructions](START%20HERE.md#one-time-upgrade-from-040763-or-earlier).

### Do I need any other plugins?

No other plugin is required. You can install and update through Community plugins without BRAT; manual and BRAT installation remain optional. The sheet has a built-in roller. **Dice Roller** is optional for 3D dice, and **Fantasy Statblocks** is optional for enhanced creature previews in Extras.

## Building a character and finding rules

### How do I create a character? Can I come back later?

Open the plugin settings and select **Create character**. The setup wizard takes you through rules edition, XP or milestone advancement, class, species or race, background, abilities, equipment, and applicable spell choices. If you close it, use **Build → Character setup** to resume. Use **Build** to level up and make later choices.

### Do I need a rules library? Can I use 2014 and 2024 options?

You can start with the included 2014 or 2024 SRD options without adding any rules notes. The plugin does not include every option from the published books. You can add compatible local Markdown notes, including CLI and homebrew notes, through the **Notes library**. Options keep their original source and edition; whether you can select one depends on the rules and prerequisites that apply.

### Why can’t I find a class, spell, feat, or item?

Check that the relevant notes folder is in the **Notes library**, or that **Show SRD character choices** is on if you’re looking for an included option. New characters use the library in plugin settings. For an existing character, check **Build → Character Foundation → Notes library** as well.

Use **Scan options** to check what the plugin sees. A large library can take a while; the scan button shows when it’s working. The scan separates library problems from rules needing automation review. A review notice does not necessarily mean a note failed to import. Both `ttrpg-cli/` and `ttrpg/` CLI tag formats are supported. Scanning does not change your characters. If an option is found but unavailable, check its edition, prerequisites, or spell-list eligibility.

### What are Notes library automation reviews? Can I still use those options?

**Yes.** The sheet found those notes. An automation review means part of a rule may need your input, not that the note failed to import. For example, the sheet might apply an item’s AC bonus for you, but leave you to decide when a situational benefit applies.

You don’t need to work through the whole list. Just check the options you add to your character. Compare the description with what’s on the sheet, then use the **Properties** cog to adjust supported rules to suit your game. You may still need to track some effects yourself.

**Library problems to check** is a separate list. Use **Open note** to inspect any issue there. Scanning doesn’t change your characters.

### Can I add homebrew or enter something manually?

Yes. Use **Install blank templates** in the plugin settings, fill in a copy, and add the folder containing your finished notes to the Notes library. You can also add options manually where the sheet offers **Add manually**, and configure supported mechanics through **Properties**. A plain rules description is useful for reference, but it does not automatically make every rule playable.

## Using the sheet at the table

### What are the review ticks and the Properties cog for?

**Finish setup** takes you to **Features** so you can check what was added. Open a feature, read its description, and check its result in Play, Actions, Spells, or Inventory. Tick it once you’re satisfied. The tick records your review; it doesn’t turn the feature on or make it work.

Use the **Properties** cog on the relevant feature, spell, or item to inspect or correct its mechanics. Where a feature has an **ⓘ** button, click it for help finding the right control.

### Why doesn’t a feature have a Use button?

Not every feature is a separate action. A passive benefit may already be included in a statistic or roll. Some benefits are options on an existing attack or damage roll, while **Available Mechanics** shows reminders for things you resolve at the table. Check the feature’s description and how-to before adding a duplicate action.

### How do I apply a bonus or advantage that only applies sometimes?

On desktop, right-click the relevant roll to open **Roll Options** and choose the applicable context if one is offered. A circumstantial **A** or **D** badge explains the condition; it doesn’t apply advantage or disadvantage automatically. Check that the condition is true at your table before using it.

### How do I upcast, cast a ritual, or use a free cast?

In **Spells**, cast from the row for the level you want. For a deliberate upcast, use the higher-level row. If the selected slot is spent, the sheet can offer eligible alternatives for you to confirm.

Eligible ritual or free casts appear as separate choices when the spell’s source allows them. Rituals don’t spend a slot; a limited free cast uses its own allowance.

### What does the sheet track for me?

It can track things like your HP, spell slots, uses, concentration, and supported effects on your character. Check **Active** to see what’s running, and end an effect there if it ends at the table and the sheet can’t detect why. You and the DM still decide what happens to other creatures, whether a situational rule applies, and when the encounter advances.

### Does changing a source note update my character automatically?

No. Your character keeps its saved setup. If Build offers **Correct source editions**, check the identified original notes and confirm the correction only when their book and edition are correct. Then use **Refresh rules** on the relevant linked record when you intentionally want to apply a source change, and review the result. Back up first if you’ve made manual corrections. A library scan doesn’t refresh your character.

## Saves, sharing, and support

### Where is my character saved? How do I back it up or move it?

Your character lives in your vault as a Markdown note linked to a separate data file. New vaults normally use `D&D Character Sheet/Character Data` for saved data; older setups may keep their existing location. Back up both the note and its data.

For a portable copy, go to **plugin settings → Characters & backups** and use **Export character** or **Back up character**. **Import character** creates a separate character instead of overwriting one. Exports can contain private notes and don’t bundle your source library or artwork. For a printable copy, use **Print / PDF** on the sheet.

### Where can I report a bug or get help?

Choose **Report an Issue** in the character sheet plugin's Settings to open a [GitHub Issues](https://github.com/TheDMsCodex/automated-dnd-character-sheet-releases/issues) draft with your plugin version already filled in. Include your Obsidian version, what you clicked, what you expected, and what happened. If it’s a rules issue, include the edition, level if relevant, and the name of the feature, item, or spell. Please don’t attach your whole vault, rules library, or unredacted character files.

Everyone can join [The DM’s Codex Discord](https://discord.gg/Y4yBN3rczc) to ask questions, share feedback and chat about the character sheet, Dungeons & Warcraft homebrew, Obsidian vaults and Markdown notes.

[Patreon Supporters and Super Supporters](https://www.patreon.com/c/thedmscodex/membership) also get a private area for direct help, previews and playtesting.
