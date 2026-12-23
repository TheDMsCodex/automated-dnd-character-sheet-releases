# Automated DnD Character Sheet

Build, level and play D&D 5e characters in Obsidian. Roll from the sheet, manage spells and equipment, and see what’s active during play. Start with the built-in 2014 and 2024 SRD options, or add your own compatible CLI and homebrew notes.

## Desktop beta

The beta and its public updates are free. Version 0.40.828 requires Obsidian 1.15.1 or newer and has been tested on Windows desktop Obsidian 1.15.1 with a local, non-synced vault. Start in a separate test vault and keep a backup. This desktop-only build is not available on mobile; macOS, Linux and vault sync remain untested. The JavaScript file is slightly above the Obsidian Sync Standard 5 MB per-file limit.

**Updating from 0.40.763 or earlier?** The official-directory identity is now `automated-dnd-character-sheet` (display name **Automated DnD Character Sheet**). Back up your vault, disable the old installation, keep its settings until verified, and follow the [one-time upgrade guide](START%20HERE.md#one-time-upgrade-from-040763-or-earlier). Character notes, data and templates stay in their existing locations. The new installation copies validated previous settings only if it has no settings of its own and refuses to start if the old plugin is enabled.

- [Official Obsidian Community listing](https://community.obsidian.md/plugins/automated-dnd-character-sheet)
- [Setup and update guide](START%20HERE.md)
- [Frequently asked questions](FAQ.md)
- [Download the current Windows beta and read the release notes](https://github.com/TheDMsCodex/automated-dnd-character-sheet-releases/releases)
- [Beta licence](LICENSE) and [third-party notices](THIRD-PARTY-NOTICES.txt)

Install and update directly through Obsidian's Community plugins: **Settings → Community plugins → Browse → Automated DnD Character Sheet → Install → Enable**. The plugin remains a free public beta.

Already using BRAT? Update to the current version first, confirm your characters and settings, then [remove only the repository from BRAT's tracking list](START%20HERE.md#switch-from-brat-to-community-updates). Do not uninstall the character sheet. Future updates can be checked through **Settings → Community plugins → Check for updates**. No rules library or other plugin is needed to create a character; Dice Roller and Fantasy Statblocks are optional integrations.

Open Settings and choose **Create character** to start the initial setup wizard for a new character, or reopen an existing character note. Review your Features and their Properties before play. The character note links to companion JSON data; back up both. The sheet assists the player, not the DM's encounter tracking.

## Screenshots

![Desktop Play overview](screenshots/play-desktop.png)

![Desktop Actions view](screenshots/actions-desktop.png)

## Feedback and support

[Feedback and bug reports](https://github.com/TheDMsCodex/automated-dnd-character-sheet-releases/issues) are welcome. Tell me your Obsidian version, what you tried, what you expected and what happened. Please don’t include your vault, rules library or unredacted character files.

Everyone’s welcome in [The DM’s Codex Discord](https://discord.gg/Y4yBN3rczc). Come chat about the character sheet plugin, Dungeons & Warcraft homebrew, Obsidian vaults and Markdown notes.

[Patreon Supporters and Super Supporters](https://www.patreon.com/c/thedmscodex/membership) also get a private area for direct help, previews and playtesting.

## Access, licence and privacy

No account or payment is required to use the plugin. Patreon memberships provide optional direct support, and the plugin links to Buy Me a Coffee for voluntary support.

The original plugin is closed source and proprietary, copyright © 2026 Luke Griffiths (The DM's Codex). The source is maintained in a separate private repository. The official Obsidian review can verify it through the Community directory GitHub App; the distributed runtime is public. See the [licence](LICENSE).

Character notes, companion data, rules parsing and dice calculations stay local. There is no client-side telemetry or automatic upload of vault or character data. Diagnostic logging is optional and local. Settings support, documentation and issue links open the relevant website when clicked; an issue draft includes only the plugin version and blank reproduction fields. Remote portraits or images you link may contact their image hosts. Review and redact any report or screenshot before posting it.

The plugin reads and writes notes, character data, recovery files, templates and imported portrait copies inside the current vault. During the one-time installation-ID migration, it reads the vault's local enabled-plugin list and the disabled old plugin's settings, then saves validated settings in its own folder. It never changes the enabled-plugin list, old settings or character file locations. Import reads the file you explicitly choose; export and Print/PDF use your selected system destination. It does not scan arbitrary folders outside the vault or install its own updates.

The plugin uses Obsidian's vault file lists to locate character notes, templates, portraits and configured Notes library content. It writes to the system clipboard only when you choose Copy report in settings; it does not read clipboard contents. Review and redact the report before copying: system clipboard history, sync or clipboard utilities may retain or transmit anything you copy. The bundled SRD data is stored in a lossless archive to reduce the plugin's download size. It is decoded locally; the rules content and automation are unchanged.

## Third-party attribution

This work includes adapted material from the [System Reference Document 5.1](https://dnd.wizards.com/resources/systems-reference-document) and [System Reference Document 5.2.1](https://www.dndbeyond.com/srd) by Wizards of the Coast LLC, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The catalogue adapts the [your5e Markdown transcription](https://github.com/your5e/5e-srd-markdown/tree/f1f5060fd975aa2ffc3e4b336560ded479934d80) into character-facing notes. Preact and Zod are MIT licensed. See the [full third-party notices](THIRD-PARTY-NOTICES.txt) for attribution, licence texts and details of the adaptations. Rights in these materials are not restricted by the plugin's proprietary licence.

This is an independent community plugin, not an official product of Obsidian or Wizards of the Coast.
