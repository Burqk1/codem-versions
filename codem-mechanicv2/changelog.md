## 2.1.4 - 2026-12-21

- Fix: game crash with stance on bikes and trikes
- Fix: stance no longer lands on a reused vehicle handle
- Fix: only configured engine sounds are played
- Fix: boost trail on add-on cars without the exhaust bone
- Fix: backfire no longer forces mod kit 0 on add-on cars
- Backfire pops relayed at most once every 80 ms per driver

### Changed files

fxmanifest.lua: version 2.1.4
client/cl_ride.lua: four-wheel check, checked values
client/cl_tuner.lua: engine sound list, four-wheel check
client/cl_boost.lua, client/cl_popbang.lua: add-on cars
server/sv_popbang.lua: pop limit

## 2.1.3 - 2026-11-26

- Shops, garages and stashes now build when the list loads late
- Stance: every-frame wheel fix only on vehicles that drift
- Repair kits: new parts flag puts doors, hood, trunk back on
- Full repair kit has parts on by default

### Changed files

fxmanifest.lua: version 2.1.3
client/admin/cl_admin.lua: shop sync retry
modules/garage, shop, stash client.lua: wait for shops
client/cl_policenitro.lua, client/cl_repair.lua
client/cl_ride.lua: stance drift check
modules/editable/client.lua: parts repair
config/config.lua: parts in the full repair kit

## 2.1.2 - 2026-10-23

- Fixed stance wheels flickering while driving
- List layout: vehicle card stays visible in every step
- Paint swatch shows its name on hover
- Paint search above the palette, all finishes

### Changed files

fxmanifest.lua: version 2.1.2
client/cl_ride.lua: stance wheels every frame when moving
locales/*.json: menu.searchPaint
html/: rebuilt

## 2.1.1 - 2026-10-22

- Admin panel shop editor: Showcase / List / Classic picker
- New Config.AdminShop.menuLayout for the admin tuning menu

### Changed files

fxmanifest.lua: version 2.1.1
server/admin/sv_admin.lua: menuLayout from the shop editor
config/config.lua: Config.AdminShop.menuLayout
html/: rebuilt

## 2.1 - 2026-10-22

- Classic menu layout: the original 1.3 tuning menu is back
- Settings > Menu Layout: Showcase, List or Classic
- Layout saved message, failed save reverts the picker
- White boxes in the tablet and admin panel made dark
- Long layout descriptions no longer cut off
- cdmflatbed model and vehicles.meta updated
- cdmflatbed no longer spawns in traffic

### Changed files

fxmanifest.lua: version 2.1
client/cl_mgmt.lua, server/sv_mgmt.lua: classic layout
client/cl_tuner.lua: classic layout sent to the menu
locales/*.json: layoutSaved, layoutClassic
html/: rebuilt
codem-flatbed: yft, vehicles.meta, handling.meta

## 2.0 - 2026-10-20

- Full redesign: tablet, tuning menu, overlays, admin panel
- Tablet: icon rail (Q/E), lift home, nearby vehicles inline
- Orders split into To install / To invoice
- Tuning menu: bottom dock, photo cards, Work Order column
- Tuning keys: Q/E, A/D, arrows, Z/C, Enter, F
- Per shop menu layout: Showcase or List (Settings)
- Admin: search players and add them to the shop job
- Shop logo shown on the mechanic tablet
- Default tuning colour is now pink, saved themes kept
- 30 languages, pick one with Config.Locale
- English typos fixed
- No database or config migration needed

### Changed files

fxmanifest.lua: version 2.0
html/: new interface
client/cl_tuner.lua: menu layout
client/cl_mgmt.lua, server/sv_mgmt.lua: save layout
client/cl_core.lua: shop logo on the tablet
client/admin/cl_admin.lua: player search, add to job
server/admin/sv_admin.lua: player search, add to job
config/config.lua: language list
locales/*.json: 28 new languages, new texts

## 1.3 - 2026-10-11

- French language added (locales/fr.json)
- UI texts read from locales at runtime, no rebuild needed
- New locale = copy en.json, translate, set Config.Locale
- Config.CleaningKit.removeChance: chance a use removes kit
- Fixed: chameleon paints 223-242 had no effect
- carcols_gen9 and carmodcols_gen9 meta files added
- Vanilla flatbed no longer replaced, tow job uses cdmflatbed
- cdmflatbed model and vehicles.meta updated
- Spray gun mist shows on painters who stream in later
- Lighter nitro prop, flatbed and stance loops

### Changed files

fxmanifest.lua: version 1.3, gen9 meta files
locales/fr.json: new
shared/locale.lua: locale tables passed to the UI
client/cl_core.lua: appReady sends the locale tables
html/: rebuilt, locales loaded at runtime
config/config.lua: Locale comment, removeChance
server/sv_repair.lua: cleaning kit remove chance
asset/meta: carcols_gen9.meta, carmodcols_gen9.meta
client/cl_spraygun.lua: remote mist waits for the ped
client/cl_boostprop.lua: lighter prop loop
client/cl_flatbed.lua: lighter bed loop
client/cl_ride.lua: stance pose every 250 ms
codem-flatbed: cdmflatbed model, vehicles.meta
codem-mechanicv2-props: vanilla flatbed files removed

## 1.2 - 2026-09-07

- Muted backfire, anti-lag, two-step stay muted after respawn
- Mute is stored on the tuning record via popbang:persist RPC
- Server checks driver seat, plate and that the part is fitted
- Works with Config.Backfire disabled, systems are separate
- Mute survives cart purchases and orders while part is fitted
- Removing the part clears its mute, reinstall starts unmuted
- Browsing the catalog no longer empties the cart
- Unconfirmed previews revert on panel exit and on purchase
- Removing a cart item also drops its live preview

### Changed files

client/cl_carpanel.lua: mute toggle persisted via RPC
client/cl_ride.lua: re-applies stored mute flags on enter
server/sv_popbang.lua: new popbang:persist RPC with checks
server/sv_tuner.lua: CarryPopbangOff keeps mute flags on buy
server/sv_tickets.lua: order persistence keeps mute flags
web/src/App.tsx: cart and preview separated, html rebuilt

## 1.1 - 2026-09-04

- Plate transfer now moves tuning data to the new plate
- Preview no longer changes the vehicle's plate
- One canonical plate key across caches and database
- Padded plate rows from older versions migrated on start
- Tuning build persists on rows with old padded plates
- Version checker reports new releases on server start
- Console command codem-mechanicv2:version re-checks manually

### Changed files

shared/utils.lua: added NormalizePlate and PlateKey
server/sv_vehdata.lua: props writer, transfer fix, migration
server/sv_tuner.lua: extras cache keyed by canonical plate
server/sv_inspect.lua: condition cache, saveCondition, RPCs
server/sv_tickets.lua: order plate and props via helpers
server/sv_detailing.lua: uses the shared plate helpers
server/sv_neon.lua: uses the shared plate helpers
server/sv_policenitro.lua: uses the shared plate helpers
client/cl_tuner.lua: preview plate restore fix
client/cl_detailing.lua: uses the shared plate helpers
client/cl_tickets.lua: uses the shared plate helpers
server/versionchecker.lua: new, update notice and changelog
fxmanifest.lua: loads versionchecker.lua, version 1.2
