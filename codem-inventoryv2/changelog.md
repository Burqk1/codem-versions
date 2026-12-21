## 2.49.2 - 2026-12-21

- Fix: worn garment no longer lost with full pockets or weight
- Fix: a garment taken off that does not fit is dropped at feet
- Fix: clothing items work with codem-lib without IsBlocked

### Changed files

fxmanifest.lua: version 2.49.2
clothingitems/server/catalog.lua: wear slot, drop at feet
clothingitems/server/main.lua: same rules on sync
clothingitems/client/main.lua: older codem-lib

## 2.49.1 - 2026-11-12

- Fix: putting a weapon away no longer runs twice (spam)
- Fix: ammo added to a held weapon item is kept
- Fix: double encoded saved inventories read correctly
- Broken saved inventories read as empty, console warning

### Changed files

fxmanifest.lua: version 2.49.1
client/weapons.lua: put away runs once, saved ammo kept
server/db.lua: saved inventories read safely

## 2.49.0 - 2026-10-20

- 30 languages, pick one with Config.locale
- Admin vehicles: open trunks and gloveboxes listed too
- Admin vehicles: owner looked up by plate
- Weapon check every 100 ms instead of every frame
- Admin player and vehicle cache refreshes on time
- Missing texts added: vehicle storage, inventory, item
- Config.locale default is now 'en'
- New item image: racingtablet

### Changed files

fxmanifest.lua: version 2.49.0
client/weapons.lua: weapon loop
server/admin.lua: open trunks and gloveboxes, cache
shared/config.lua: Config.locale en
locales/*.json: 28 new languages, new texts
build/: rebuilt

## 2.48.0 - 2026-10-11

- New look Command: dark glass, hairline grid, italic titles
- Command is the new default look, with square corners
- Wear and pocket slots show real object silhouettes
- Key hint bar in Command: ESC, ALT, SHIFT
- Old default: style = 'glass', shape = 'rounded' in config
- Players who saved their own look keep it

### Changed files

fxmanifest.lua: version 2.48.0
build/: rebuilt, Command look and fonts
client/inventory.lua: command accepted as a look
shared/config.lua: default look command, square
locales/en.json: Command look and key hint texts
locales/tr.json: Command look and key hint texts
README.md: icon credits

## 2.47.1 - 2026-10-09

- Fixed: emoji in item data made saves fail, items lost
- utf8 inventory columns converted to utf8mb4 at start
- A refused row no longer stops the other saves
- Error when a second qb-inventory resource is running
- Vest armour no longer reset by other scripts
- Hooks via codem-lib belong to the real script
- Hooks of restarted scripts are dropped, not errored
- Ammo defined in data/items.lua loads the weapon
- Weapons with undefined ammo are listed at start
- Square style: amount badge corners square
- android_phone item added
- Fishing simulator item images added

### Changed files

fxmanifest.lua: version 2.47.1
server/db.lua: utf8mb4 columns, row save fallback
server/qbcompat.lua: second qb-inventory warning
server/exports.lua: registerHookFrom, removeHooksFrom
server/hooks.lua: hook owner, dead hooks dropped
server/items.lua: ammo from data/items.lua
clothingitems/client/main.lua: vest armour tracking
data/items.lua: android_phone
locales/en.json: dup_ammo
locales/tr.json: dup_ammo
build/: rebuilt
codem-inventory-images/images: fishing item images

## 2.47.0 - 2026-10-04

- ox_inventory 2.44.1 compatibility pass, exports and events
- client.export/event run at once, useItem gives bar+consume
- Usable callback runs when consume is not set (or 0)
- Armed use refused except ammo, parts and allowArmed
- Degrade-only items stay at 0%; add decay = true to delete
- AddItem export: no weight check, returns slot table
- Weapon registered = owner name, police POL serials
- Keyboard returns an array like ox_lib inputDialog
- Default radio item no longer has the mm_radio event
- Fixed: text metadata stopped the save loop
- Server verifies item use, double click uses one item
- SetSlotCount, ReturnInventory, drops keep extra items
- RegisterShop reads jobs; durability action fuel only
- Unopened stash/trunk/glovebox ids resolve like ox
- forceOpenInventory skips checks, returns the id
- invBusy, invHotkeys, canUseWeapons respected
- Cancelled progress bar no longer locks the inventory
- Client Items()/ItemList() filled from start, ox shape
- createItem hook after defaults, for every new item
- RemoveItem, RegisterStash, temp stash, nearby fixed
- currentWeapon.ammo, disarm, weaponWheel, ignoreWeapons
- Throwables stack; fractional consume keeps the clock
- Use button refreshes when an item script starts late
- Join clothing sync no longer plays the dress bar
- Console command codem-inventoryv2:item <name>

### Changed files

fxmanifest.lua: version 2.47.0
client/: items, exports, inventory, weapons, state
server/: actions, inventory, exports, items, weapons
shared/: utils, config, commands
clothingitems/: client/main, server/main, catalog
data/items.lua: decay = true example, radio event
locales/en.json: new texts
locales/tr.json: new texts
docs/: exports, events, hooks, items, weapons

## 2.46.0 - 2026-10-03

- Console lists item definition problems on start
- Same item written twice in one data file, with lines
- Same name in items, Weapons, Ammo, Tints or Components
- Names that differ only in letter case
- qb-core shared items with another label, weight, unique
- Fixed: items with their own use ran the usable callback
- One item was used up twice; with one, the script failed
- consume = 0 no longer needed on every item
- Docs updated, new Pockets page

### Changed files

fxmanifest.lua: version 2.46.0
server/items.lua: item definition check
server/actions.lua: usable callback only when consume = 0
locales/en.json: dup_* console lines
locales/tr.json: dup_* console lines
docs/: updated, items/pouches.md added

## 2.45.9 - 2026-09-30

- Fixed: ESX name = count inventories broke the player load
- ESX items go to free slots, unknown ones listed in console
- Fixed: swap put any item into a clothes bag or wardrobe
- Fixed: taser with no ammo item said out of ammo, never fired
- Taser without an ammo item fires freely, still wears down

### Changed files

server/inventory.lua: reads the ESX name = count layout
server/backpacks.lua: skips entries that are not items
server/actions.lua: swapped item checked against the bag
clothingitems/server/main.lua: wardrobe swap checks both
client/weapons.lua: taser without a registered ammo item

## 2.45.8 - 2026-09-28

- Fixed: characters undressed on join, clothes in wrong slots
- Wear box move reads the data and runs on every join
- Pocketed garment matching the ped goes back to its box
- Fixed: costume scripts (wingsuit, scuba) became clothing items
- Skin is saved from the wear boxes, not read off the ped
- Fixed: blacklisted codem-clothing pieces became items
- Fixed: carried props multiplied or stayed in the hands
- Carried prop is drawn locally for every player
- Fixed: armour reset on a slow join
- Fixed: auto reload left the clip empty
- Shop amount limit raised from 99 to 999
- Fixed: pockets missing with Config.clothing = false
- New invtest wear tests for the wear box move
- Requires updated codem-lib and codem-clothing

### Changed files

clothingitems/server/legacy.lua: data driven wear box move
clothingitems/server/main.lua: pockets, blacklist, armour
clothingitems/client/main.lua: skin from boxes, armour guard
client/carrying.lua: state bag + local prop
client/weapons.lua: clip check and fallback on reload
server/tests.lua: wear group tests
web/src/components/Pouches.tsx: new, pocket row
web/src/components/Inventory.tsx: pockets without character
web/src/components/Cart.tsx: BUY_MAX 999
build: rebuilt
codem-lib wardrobe/client.lua: save from boxes, blacklist
codem-clothing client/compat.lua: save given slots
codem-clothing client/creator.lua: isClothingBlocked export

## 2.45.5 - 2026-09-25

- Pockets for phone, wallet, cash and radio (Config.pouches)
- Each pocket takes only its own items; one slot per pocket
- Pocket row is a block in arrange mode: move, scale, turn
- Worn outfit set opens and its pieces change in place
- Clothing dropped on a wear box swaps with the set's piece
- 8 coloured parachute items, canopy by parachuteIndex
- Crafting blueprints: recipe locked until the item is used
- Blueprint item teaches its recipe for good, then is used up
- Learned blueprints stored in codem_inventory_blueprints
- Exports: LearnBlueprint, ForgetBlueprint, HasBlueprint
- Export: GetBlueprints
- Config.steal.enable = false turns robbing players off
- Item buttons without a group show in the right-click menu
- Sample lockpick recipe is locked behind lockpick_blueprint
- Fixed: Open on an outfit set closed the inventory
- Fixed: Ctrl / Alt + number fired the hotbar
- Fixed: counts from a million up spilled out of the slot
- Fixed: parachute reserve let F cut and reopen the canopy
- Fixed: parachute pack put into the pockets as a bag
- Fixed: item pictures on server builds that sandbox node fs
- Fixed: container tooltip durability from other inventories
- Fixed: a text degrade value slipped through
- Fixed: version check read codem-clothing's version
- Requires updated codem-inventory-images

### Changed files

fxmanifest.lua: server/blueprints.lua added
shared/config.lua: Config.pouches, Config.steal.enable
shared/utils.lua: pocket slots, gridEnd, steal switch
shared/clothing.lua: outfit set Open keeps inventory open
server/blueprints.lua: new, learned blueprints, recipe lock
server/inventory.lua: pocket stacking, slot count, page data
server/actions.lua: pocket checks, steal, blueprint lock
server/items.lua: blueprint field, degrade fix
server/exports.lua: blueprint exports
server/main.lua: benches sent per player
server/writer.js: pictures via codem-inventory-images
server/admin.lua: missing image resource message
server/versionchecker.lua: key codem-inventoryv2
client/main.lua: hotbar ignores modifiers, steal switch
client/items.lua: keepOpen buttons
client/weapons.lua: parachute rewritten, no reserve
client/carrying.lua: grid end without pockets
migration/: grid end without pockets
clothingitems/server/main.lua: worn set editing and swap
clothingitems/server/legacy.lua: grid end without pockets
clothingitems/client/main.lua: redress, parachute pause
data/items.lua: 8 parachutes, lockpick_blueprint
data/crafting.lua: blueprint field
locales/en.json: pouch, set swap, blueprint keys
locales/tr.json: pouch, set swap, blueprint keys
docs/: crafting blueprints, server exports
build/: rebuilt
