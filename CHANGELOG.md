# ItemWatch

## v2.4.0

### Added
- The item box now stays out of the way during the new-player tutorial (Exile's Reach), where the screen is already crowded. A chat line tells you when it's hidden, and `/iw show` (or a click on the minimap button) brings it back. You can turn this off with the new "Hide box in the new-player tutorial" checkbox in the settings.

## v2.3.9

### Changed
- Removed the support link from the in-game settings page (Blizzard asks that donation links stay on the download pages). The settings page is now called Contact.

## v2.3.8

### Changed
- Ready for patch 12.1.7 (December 1): ItemWatch is now marked compatible, so it won't show as out of date.

## v2.3.7

### Added
- The NerdyBertie page in Options > AddOns now lists Chum Chimes, a friendly chime when guildies or friends are in your zone or right near you.

## v2.3.6

### Added
- The NerdyBertie page in Options > AddOns now lists Pinkies Up!, a tea-sipping fish who says grats for every achievement.

### Fixed
- If a built-in game sound (like Achievement Ding) doesn't exist on your version of the game, ItemWatch now plays the default sound instead of staying silent.

## v2.3.5

### Added
- New "Only show what I still need to buy" checkbox at the top of the Shopping List. Turn it on and reagents you already have enough of are hidden, leaving just what's left to buy. Raise a recipe's quantity and a hidden reagent comes back as soon as you're short on it. It's off by default.

## v2.3.4

### Fixed
- A rare repeat of the "goal reached" sound: the check that a goal is no longer met now only counts real bag changes, not item-info updates from the game.
- The Add to Shopping List button on the crafting window now always appears, even if the crafting window loaded before ItemWatch.
- Reloading during combat or a pet battle now starts the box in the right state.
- Shopping List icons now fill in on their own instead of staying as question marks.
- A custom sound ID now shows as selected (and refills its box) when you reopen settings.

### Changed
- Updated the help text about bank counting.
- Removed leftover debug messages and the /iw craftdebug developer command.

## v2.3.3

### Fixed
- The little silver/gold star on tracked crafting materials showed one level too high (a 2-star silver material showed as gold). It now matches the real rank.

## v2.3.2

### Fixed
- The box no longer pops back up after combat or a pet battle when you had hidden it yourself. A box you hide stays hidden until you show it again, and that now survives /reload and logging out.

### New
- "Reset box position and show it" button under Visibility in the settings (or type `/iw reset`). It puts the box back in the center of the screen and unhides it, which helps if the minimap button is hidden.
- Alt-click a vendor item that is bought with items (cloth, ore, gems) and ItemWatch tracks those items for you, with the goal set to the amount needed. Alt-click again for a second purchase and the goals add up.
- Items added from a vendor also count your bank and warband bank. Any item can switch this on or off in its edit popup (left-click the icon). The rest of the box still counts bags only.
- Added "HandyNotes: Seeking the Soulstones" to the list of other NerdyBertie addons on the workshop page.
- "Hide the item box" checkbox under Visibility, plus `/iw show` and `/iw hide` commands.
- "Show Shopping List" button in the settings to reopen a list you closed (same as `/iw shopping`).
- "Hide Shopping List during combat" checkbox. The list comes right back when combat ends and nothing is lost.

## v2.3.1

### Fixed
- Fixed an error ("attempt to call a nil value") that appeared after WoW patch 12.1.5. Blizzard removed the old item lookup function the item box relied on, so tracked items could be added but not drawn or refreshed until a /reload. The box now draws and updates normally again.
- Adding items from other addons, such as Ctrl-clicking a holiday's shopping list in Holiday Herald, works right away.

### Changed
- Added support for patch 12.1.5.
- The addon is now listed as "ItemWatch & Shopping List". Your tracked items and shopping lists are unchanged.

## v2.3.0

### New
- The Shopping List now holds more than one recipe at a time. Leveling a profession? Add the wrist guards, the chest and the legs, and ItemWatch adds up the materials they share, so three recipes that all use metal bars show one combined bar total.
- Each recipe on the list has its own "how many" box and an x to remove just that recipe. Clicking "Add to Shopping List" on a recipe that's already there adds one more.
- New "Clear all" button (it asks first) to start over.
- Hover Practically Pork, Plant Protein or Thalassian Fillet in the list to see where it comes from (looting and/or salvaging). Thalassian Fillet, which can only be made by salvaging, gets a small [salvage only] tag.
- The list scrolls with the mouse wheel when it gets long.

### Changed
- The X on the Shopping List window now just hides it and keeps your list. Type `/iw shopping` to bring it back.
- A Shopping List you had open when you updated carries over automatically.

## v2.2.6

### New
- The NerdyBertie page in Options > AddOns is now NerdyBertie's Addon Workshop, with a mascot and a list of my other addons (the ones you have installed are marked).

### Fixed
- The addon list on the Workshop page could show up blank until you reopened it.
