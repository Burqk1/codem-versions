## 1.0.9 - 2026-12-21

- Fix: drowning with oxygen left in the scuba tank
- Fix: scuba tank and mask move to the new ped after a swap
- Taking the gear off restores normal drowning

### Changed files

fxmanifest.lua: version 1.0.9
client/dives.lua: scuba breathing and props

## 1.0.8 - 2026-11-08

- Fix: scuba tank and mask move to the new ped on ped change
- Fix: underwater breathing stays on while scuba gear is worn

### Changed files

fxmanifest.lua: version 1.0.8
client/dives.lua: scuba gear follows the current ped

## 1.0.7 - 2026-10-19

- Dive sonar: arrow, rough distance and false signals
- Dive crate sparkles and glows when you are close
- Underwater open animation before the crate reward
- Dive board starts full, every dive type on offer
- New admin commands /fishdive and /fishtournament
- Missing dive crate model printed once in F8
- Config.Locale back to 'en'
- Version checker reports new releases on start

### Changed files

fxmanifest.lua: version 1.0.7
client/dives.lua, server/dives.lua: sonar, glow, board
server/tournament.lua: /fishtournament
config/dives.lua: sonar, openAnim, glow, max 12
config/main.lua: Config.Locale en
server/versionchecker.lua: new
locales/*.json: sonar and command texts
html/: rebuilt

## 1.0.6 - 2026-10-12

- Version checks start with the next update
