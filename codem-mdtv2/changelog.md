## 2.1.2 - 2026-12-16

- Includes the changes of 2.1.0 and 2.1.1
- Web panel is back: use the MDT from a browser
- Web panel setup with web-panel/start.bat, admin page
- Web panel connection closed until it has its own secret
- Fix: CCTV interiors stay loaded while the view is open
- Fix: medical notes formatting on tablet and web panel

### Changed files

fxmanifest.lua: version 2.1.2
client/Police/CctvView.lua: interior and area loading
server/utils/webpanel.lua, webpanel_map.json: panel bridge
server/Police/Main.lua: web panel page only when set up
server/Police/WebCredentials.lua: same check
web-panel/: browser panel, start.bat, setup.mjs, README.md
ui/dist: rebuilt

## 2.0.9 - 2026-11-09

- Box target zones for lockers, labs and shop points
- New LockerZoneSize, LabZoneSize, InteractionZoneSize
- Per-location size, rotation and distance overrides
- Medical notes show editor formatting
- Internal report and medical text cleaned before display
- codem-mdtv2-prop back in the package

### Changed files

fxmanifest.lua: version 2.0.9
client/utils/interaction.lua: box zones, size, rotation
client/Evidence/locker.lua, client/Evidence/main.lua
client/Shop/Main.lua: per-location overrides
config/Evidence/Config.lua: LockerZoneSize, LabZoneSize
config/Shop/Config.lua: InteractionZoneSize
ui/dist: rebuilt

## 2.0.7 - 2026-10-31

- Officers see only their own internal reports
- internal_reports_authority still sees every report
- Report updates go only to officers who may see them
- Authority opens on All reports, listed before My reports
- Fix: shop log finds the bought weapon by its serial
- Fix: shop log item names compared without case

### Changed files

fxmanifest.lua: version 2.0.7
server/Police/InternalReports.lua: per-officer visibility
server/Police/Main.lua: visible reports on load
server/Police/WebCredentials.lua: visible reports on load
server/Shop/Shop.lua: purchase log by serial
ui/dist/: rebuilt

## 2.0.6 - 2026-10-19

- Case and report tag counts cached, no full table scan
- Tag cache refreshed only when tags change
- Dispatch call log filter: All / Assigned / Self

### Changed files

fxmanifest.lua: version 2.0.6
server/utils/TagCountCache.lua: new, tag count cache
server/Police/Cases.lua: tag counts from the cache
server/Police/Reports.lua: tag counts from the cache
server/Police/DispatchStats.lua: call log mode filter
locales/*.json: statistics.mode
ui/dist/: rebuilt

## 2.0.5 - 2026-10-12

- Assign units dialog wider, filter buttons wrap to a new line
- Open warrant deleted: page goes back to the warrant list

### Changed files

fxmanifest.lua: version 2.0.5
ui/dist/: rebuilt

## 2.0.4 - 2026-10-11

- Roles and short notes for officers on calls and in units
- New Internal Info page Unit Roles: department role list
- Call roles and notes also shown in codem-dispatchv2
- Needs codem-dispatchv2 2.0.4+ for roles on calls
- Case and report lists sorted newest first by creation

### Changed files

fxmanifest.lua: version 2.0.4, UnitRoles.lua
server/Police/UnitRoles.lua: new, unit roles
server/Police/Units.lua: unit and call notes, roles
client/Police/Units.lua: new NUI callbacks
sql/mdt.sql: new table codem_mdtv2_unit_roles
locales/en.json: new texts
locales/tr.json: new texts
ui/dist/: rebuilt

## 2.0.3 - 2026-10-05

- Radio callsign follows the MDT unit name or badge number
- Updates on unit create, join, leave, rename and restarts
- PoliceConfig.RadioCallsign = false turns it off
- Needs codem-radiov2 with the SetCallsign export

### Changed files

fxmanifest.lua: version 2.0.3
server/Police/Units.lua: radio callsign sync
config/Police/Config.lua: PoliceConfig.RadioCallsign

## 2.0.2 - 2026-10-04

- Sound plays when another officer assigns you to a call
- Statistics: click an officer to see the calls they took
- Assign dialog filters by unit status and This call
- Units page: click a unit to list all members
- Response lists load 25 rows at a time with totals
- Your Unit card layout reworked, member list scrolls
- Chat Members only lists officers who see the channel
- Long tags cut with ..., +N counter always shown
- Scrollbars hidden in shop, modals, cases and menus
- Fixed stray dot for officers without a callsign
- New columns call_message, call_street (auto added)

### Changed files

fxmanifest.lua: version 2.0.2
server/Police/DispatchStats.lua: paging, officer calls
server/Police/Units.lua: assign event carries assigner
client/Police/Units.lua: assign sound, officer calls
sql/mdt.sql: call_message, call_street
locales/en.json: new texts
locales/tr.json: new texts
ui/dist: rebuilt

## 2.0.1 - 2026-10-03

- Unit status wheel on F6 (PoliceConfig.UnitRadial)
- Statuses: Available, Operation, On a Call, Training
- Assign dialog: x next to On call removes the officer
- New export GetCallSign: unit name or badge number
- Dispatch Calls filters: All and My Calls
- Case template previews stay inside their row

### Changed files

fxmanifest.lua: version 2.0.1, UnitRadial.lua
client/Police/UnitRadial.lua: new, status wheel
server/Police/Units.lua: statuses, GetCallSign
config/Police/Config.lua: PoliceConfig.UnitRadial
locales/en.json: statuses, remove from call
locales/tr.json: statuses, remove from call
ui/dist: rebuilt

## 2.0 - 2026-10-03

- New React tablet UI, every page reads live server data
- Units board: create, join, status; assign units to calls
- dispatch_assign: assign, unassign, priority, close calls
- Live dispatch calls, call history tab, Code 7 switch
- Personnel page: status, duty time, prime time, phone
- Discipline: warnings, reprimands, history, limit notice
- Certifications with pictures, levels, departments
- Default certification list changed, old ids not shown
- Framework, inventory, billing, phone from codem-lib
- Security: real source on server, permission checks
- Live description and location sync on cases, reports
- Database: live search, key holders, shared keys filter
- Evidence lockers load 50 at a time, no freeze on open
- Statistics: dispatch responses per officer
- Fixed: CCTV cursor blocked WASD and zoom
- Fixed: license SQL error, Invalid Date, case lock
- Locales load from Lua, no rebuild after edits
- New tables: officer warnings, reprimands, duty totals
- New table: dispatch responses; certifications level
- Requires updated codem-lib and codem-dispatchv2

### Changed files

fxmanifest.lua: version 2.0, new scripts, certificates
config/Police/Config.lua: certs, discipline, prime time
config/Config.lua: framework and inventory keys removed
sql/mdt.sql: 4 tables, certifications level column
server/versionchecker.lua: new
server/Police/Units.lua: new, units and call assignment
server/Police/Personnel.lua: new, discipline, duty totals
server/Police/DispatchStats.lua: new, response stats
server/Police/*: permission checks, paging, live sync
client/Police/Units.lua: new
client/Police/*: new UI callbacks
modules/: framework, inventory, billing via codem-lib
locales/en.json: new UI keys
locales/tr.json: new UI keys
certificates/: new badge pictures
ui/dist: rebuilt

## 1.3 - 2026-09-02
- Overview istatistik ekrani eklendi
- CCTV kayit sistemi iyilestirildi
- Web panel yetki kontrolleri duzeltildi

## 1.2 - 2026-08-10
- Warrant sure ayari eklendi
- Evidence locker bug fix
