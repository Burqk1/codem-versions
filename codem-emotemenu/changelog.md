## 1.0.6 - 2026-11-29

- Networked props spawn at most once per second on emote spam
- Cancelled prop models and anim dicts are released at once
- Hand prop models are released on timeout
- Looped particle effects no longer left behind on fast changes
- No "prop model missing" line for cancelled props

### Changed files

fxmanifest.lua: version 1.0.6
client/props.lua, client/play.lua
client/ptfx.lua, client/handprop.lua

## 1.0.5 - 2026-11-09

- /animpos works on seats: 50 cm sideways, 30 cm height, 90 deg
- Seat offset kept while seated, also on pose switch
- Scenario seat poses can be moved without standing up
- Fix: standing up during animpos closes it cleanly

### Changed files

fxmanifest.lua: version 1.0.5
client/animpos.lua: seated adjust mode
client/seats.lua: seat offset kept, used on pose switch
client/main.lua: cancel while seated

## 1.0.4 - 2026-11-07

- Quick slots now use Shift + Numpad 1-9 only
- Shift + top row numbers switch weapons again
- Quick slot bar hint shows Shift + NUM 1-9
- Shift + top row number can no longer be saved as a bind

### Changed files

fxmanifest.lua: version 1.0.4
client/keybinds.lua: numpad quick slots, no weapon key block
server/storage.lua: rejects Shift + top row number binds
html/: rebuilt

## 1.0.3 - 2026-10-25

- Shift + 1-9 (or numpad) plays the emote in that quick slot
- Works with the menu closed or open
- Shift + number no longer switches weapons when a slot is set
- Plain number keys no longer play slots inside the menu
- Admin panel emote lists have a visible scrollbar

### Changed files

fxmanifest.lua: version 1.0.3
client/keybinds.lua: Shift + number quick slots
client/menu.lua: Menu.SlotEmote
client/main.lua: uses Menu.SlotEmote
html/: rebuilt

## 1.0.2 - 2026-10-18

- Emote key binds: Shift/Alt + key per emote, saved per player
- New Config.Keys.wheel: separate quick wheel key
- Config.Keys accept mouse buttons (MOUSE_MIDDLE ...)
- Props created on the client, removed with the emote
- Scenario props cleaned up when a scenario emote ends
- Seats follow the chair when it streams in again
- Invisible players not listed for shared emotes and groups
- Favourites and slots kept when an emote is missing
- Crouch at normal speed, no double press with stealth key

### Changed files

fxmanifest.lua: version 1.0.2
client/keybinds.lua: new, emote key binds
server/storage.lua, server/main.lua: key binds saved
sql/emotemenu.sql: binds column
client/main.lua, shared/config.lua: wheel key, mouse
client/props.lua, server/props.lua: client props
client/play.lua: scenario prop cleanup
client/seats.lua, client/modules.lua: seat, crouch
client/group.lua, client/shared.lua: invisible players
locales/*.lua: new keys, 30 languages
html/: rebuilt

## 1.0.1 - 2026-10-15

- Do together works on every emote, nearby list scrolls
- New prompt bar for invites, requests and seats (no TextUI)
- Key labels no longer all show as PGDN
- Config.Keys.animposEdit checked against FiveM key names
- Hands up on the cancel key no longer cancels itself
- Fast switching no longer leaves the ped stuck in an emote
- Leftover props removed on quick stop and ped change
- Brand text under the menu title comes from locales

### Changed files

fxmanifest.lua: version 1.0.1
client/play.lua: stuck emote fix
client/props.lua, server/props.lua: leftover prop fix
client/shared.lua, server/shared.lua: do together
client/buttons.lua: prompt bar
client/group.lua, client/seats.lua: prompt bar
client/main.lua, client/nui.lua: key labels
client/animpos.lua, shared/config.lua: animpos keys
locales/*.lua: new keys, 30 languages
html/: rebuilt
