# RSA335

A modified version of **RSA (Raeli's Spell Announcer)** for **World of Warcraft 3.3.5a (WotLK)**.

The original 3.3.5 version of RSA is missing many spells. This version is based on an early Cataclysm release (version 2.21), which includes most of the proper WotLK spells, with additional modifications to restore compatibility with the 3.3.5 client.

## Table of contents

- [Features](#features)
- [Installation](#installation)
- [Changes](#changes)
  - [Added](#added)
  - [Improved](#improved)
  - [Removed](#removed)
  - [Fixed](#fixed)
- [Testing status](#testing-status)
- [Remaining To Do](#remaining-to-do)
- [Known issues and limitations](#known-issues-and-limitations)
- [Repository layout](#repository-layout)
- [License](#license)

## Features

- **WotLK spell compatibility:** Based on RSA version 2.21, retaining most of the WotLK abilities that are missing from other 3.3.5 versions.
- **Additional spell announcements:** Added Barkskin announcements and Ardent Defender heal notifications.
- **Improved crowd control announcements:** Supports resisted and immune notifications for 14 crowd control and utility abilities.
- **WotLK compatibility fixes:** Removed Cataclysm-only abilities and adjusted spell handling for the 3.3.5 client.
- **Customizable announcements:** Supports configurable announcement messages, including spell, target, amount, and miss type placeholders.

## Installation

1. Download the repository or release ZIP and extract the addon folders into:

   ```
   World of Warcraft\Interface\AddOns\
   ```

2. Confirm the following folders exist:

   ```
   Interface\AddOns\RSA\
   Interface\AddOns\RSA_Options\
   ```

3. Restart the game or type `/reload`.
4. Ensure **RSA** and **RSA_Options** are enabled on the AddOns screen.

## Changes

Changes made on top of RSA version **2.21**.

The version numbers in `RSA.toc` and `RSA_Options.toc` have not been changed.

### Added

**Druid: Barkskin (22812)**

- Announces when Barkskin is activated and when it fades.
- Supports Start and End announcements.
- Self-only spell; Whisper announcements are not available.
- Default messages:
  - Start: `[LINK] Activated!`
  - End: `[LINK] Faded!`
- Raid and Party announcements are enabled by default. Local, Custom Channel, and Say are disabled.
- Added the default configuration entry and combat-log handlers to `Core.lua`.
- Added a dedicated Barkskin settings page to `Options.lua`, positioned above Survival Instincts.
- Added Barkskin to the "Set to all spells" custom channel list.

**Paladin: Ardent Defender heal announcement (66235)**

- Added a separate announcement for Ardent Defender's healing effect.
- The heal (66235) is a separate spell from the buff (31852), which previously prevented the heal from being announced.
- Added a configurable Heal message supporting `[SPELL]`, `[LINK]`, `[TARGET]`, and `[AMOUNT]`.
- Default message: `[LINK] healed for [AMOUNT]!`
- Added a `SPELL_HEAL` handler to `Core.lua`, following the same approach as Lay on Hands.
- Added a Heal message textbox to the Ardent Defender settings page.
- Updated the settings help text to include `[AMOUNT]`.
- Added the required localization strings to `Locale-enUS.lua`.
- Whisper announcements are not available because the heal only affects yourself.

The Ardent Defender heal announcement has been verified working in game.

### Improved

**Resist and Immune announcements for crowd control spells**

Previously, these spells only announced when their effects started and ended. They now also announce when an ability is resisted, missed, or when the target is immune.

Affected spells:

| Class | Spells |
|---|---|
| Druid | Cyclone, Hibernate |
| Mage | Polymorph |
| Priest | Shackle Undead |
| Rogue | Sap, Blind, Dismantle |
| Shaman | Hex, Bind Elemental |
| Warlock | Banish, Fear, Seduce |
| Paladin | Repentance |
| Warrior | Disarm |

Implementation details:

- Added **Resisted** and **Immune** message fields to each affected spell's settings page.
- Added support for the `[MISSTYPE]` placeholder (Missed / Resisted / Immune).
- Default Resisted message: `My [LINK] [MISSTYPE] [TARGET]!`
- Default Immune message: `[TARGET] is [MISSTYPE] to my [LINK]!`
- Hibernate, Polymorph, and Shackle Undead already had unused Immune defaults; their original wording was retained.
- Added the corresponding combat-log handlers to `Core.lua`.
- Updated the spell settings help text to describe the new missable-spell functionality.
- Added two new configurable message fields to each of the 14 affected spell settings pages.
- Whisper announcements are not used because these abilities target enemies.
- Warlock pet abilities, such as Seduce, are supported through the existing player-or-pet source check.

### Removed

**Cataclysm-only abilities**

RSA was originally designed for Cataclysm (Interface 40000). The following abilities do not exist in WotLK and were removed from `Core.lua` and `Options.lua`.

| Class | Removed abilities |
|---|---|
| Druid | Skull Bash (80964, 80965) |
| Mage | Time Warp (80353) |
| Paladin | Guardian of Ancient Kings (86150, 86657, 86674, 86701), Rebuke (85285) |
| Priest | Leap of Faith (73325), Power Word: Barrier (62618, 81781) |
| Shaman | Bind Elemental (76780) |
| Warlock | Singe Magic (Imp) (89808) |

For each removed ability, the following were removed:

- Default configuration entries.
- Combat-log handlers (Start, End, Interrupt, Resist, and Immune).
- Corresponding settings pages.
- Entries in the "Set to all spells" custom channel list.

Additional WotLK compatibility changes:

- **Cleanse Spirit:** Removed the Cataclysm-only Purify Spirit spell ID (77130). The WotLK spell ID (51886) remains unchanged.
- **Ardent Defender:** Removed the Start and End announcements for the passive buff (31852), which cannot trigger as an activated ability in WotLK. The Heal announcement (66235) remains available.
- **Power Word: Barrier:** Removed the now-unused trailing section of `Core.lua` that handled events from other players. This section was only used by Power Word: Barrier.

### Fixed

**Druid: Set to all spells custom channel list**

- Fixed a typo in `Options.lua`: `FrenziedRegneration` was missing an `e`.
- The incorrect entry caused a nil-index error when a Druid clicked the button.
- As a result, every Druid spell listed after Frenzied Regeneration (Hibernate, Innervate, Skull Bash, Growl, etc.) was not updated.
- Corrected the spelling to `FrenziedRegeneration`.

**Rogue: Blind default message**

- Renamed an unused `Resist` default message to `Resisted`.
- This aligns the default configuration with the new combat-log handler and settings textbox.

## Testing status

<badge color="success">Verified in game</badge>

- Ardent Defender heal amount announcement (66235).

<badge color="warning">Not yet tested in game</badge>

The following changes have been code-reviewed and structure-checked only:

- Barkskin Start and End announcements.
- Resist and Immune announcements for the 14 affected spells.
- Druid "Set to all spells" custom channel list typo fix.
- Removal of Cataclysm-only abilities and related settings.

Additional testing is recommended to confirm:

- The addon loads without errors.
- Spell Options pages open correctly for each class.
- New announcements trigger correctly during combat.
- Existing spell announcements remain functional.

**Ardent Defender troubleshooting**

If the heal announcement stops working after a game patch, check the combat log for the spell ID actually being used and update the corresponding `spellID ==` condition in `Core.lua`.

## Remaining To Do

The following items are carried over from `To_Do.txt`:

- [ ] Add Avenger's Shield — Interrupt announcement only.
- [ ] Add Resurrection tracking.
  - A previous implementation was attempted and subsequently removed because the announcements did not work in game.
  - Reimplement from scratch after investigating resurrection-related combat-log events.
- [ ] Add the ability to play sounds for Local announcements.

## Known issues and limitations

**WotLK spell ranks**

WotLK assigns separate spell IDs to many abilities for each rank. However, this addon was originally written for Cataclysm and generally lists only one spell ID per ability.

As a result, some announcements may only trigger for one rank of a spell.

Potentially affected spells include:

- Hand of Protection
- Hand of Sacrifice
- Lay on Hands
- Dispel Magic
- Banish
- Fear
- Hibernate
- Shackle Undead
- Sap
- Pummel
- Shield Bash
- Kick
- Purge
- Spell Lock
- Devour Magic

These examples are based on memory and have not yet been verified against a spell database.

**Additional notes**

- The Mage Teleport list appears to be missing Teleport: Darnassus (3565).
- Polymorph: Turkey (61780) exists as a spell ID, but players cannot learn it. Its presence is harmless.

## Repository layout

```
RSA335/
  RSA/
    Core.lua
    Locale-enUS.lua
    ...
  RSA_Options/
    Options.lua
    ...
  README.md
  To_Do.txt
```

## License

See [LICENSE](LICENSE) for license information.