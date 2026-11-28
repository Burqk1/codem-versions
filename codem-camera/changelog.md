## 1.4 - 2026-11-28

- Per-player and server limits for boards and hung photos
- /clearframes removes a player's photos and boards (admin)
- /clearframesnear removes photos and boards around you
- /frameowner shows who owns the nearest photo or board
- Admins can take down anyone's photo or board
- New Config.Admin: ACE permissions and command names

### Changed files

fxmanifest.lua: version 1.4
server/admin.lua: new
server/board.lua, server/frame.lua: limits, admin removal
config/Config.lua: limits, Config.Admin
config/locales/*.lua: new texts

## 1.3 - 2026-09-29

- Fixed ox_inventory shops refusing to sell the Polaroid Camera, Polaroid Photo, Photo Album and Photo Board - the item exports rejected the purchase instead of only handling use

### Changed files

server/main.lua: useCamera and usePhoto no longer block non-use events
server/album.lua: useAlbum no longer blocks non-use events
server/board.lua: useBoard no longer blocks non-use events
fxmanifest.lua: version 1.3

## 1.2 - 2026-09-08

- Fixed Fivemanage uploads failing silently, so no photo was ever saved when Fivemanage was the selected provider
- Fivemanage now uploads through the server instead of the NUI, so the API key never reaches the game client
- Fivemanage endpoints moved to the current v3 API
- Framing a photo now re-uploads correctly on Fivemanage instead of losing the framed image
- The provider name in UploadConfig.lua is no longer case sensitive

### Changed files

config/UploadConfig.lua: provider value lowercased, Fivemanage v3 endpoints
server/upload.lua: Upload.Fivemanage added, provider name normalised
server/main.lua: serverUpload handles the fivemanage provider
client/main.lua: fivemanage routed through the server

## 1.1 - 2026-09-05

- Fixed a script error firing every few seconds that also stopped players who walked up later from seeing a photo in someone's hand or an open album
- Album pages now fill their texture instead of a small corner of it, cutting video memory per page from about 58 MB to 2.4 MB while rendering sharper - fixes the large FPS drop when opening the album
- Version checker reports new releases on server start
- Console command codem-camera:version re-checks manually

### Changed files

config/Config.lua: album page uv and pageRes
server/handsync.lua: Reading table declared before it is used
server/versionchecker.lua: new
codem-camera-props/stream/album.ydr: page UVs remapped to fill 0..1
