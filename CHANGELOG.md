# Changelog

Graphene Auto's own versions, newest first. Like Gearslip, it is alpha software. Its version
numbers are its own, not Gearslip's; each release says which Gearslip release it brings in.

## Unreleased

Brings in Gearslip 0.5.2-alpha, commit by commit. Left out: Gearslip's usage notes, donations
and its own branding (the 0.5 intro, Works with badges, Gearslip apps), commands from other apps,
your own speech and AI servers, and plain http in the browser. Gearslip's favourite contacts wait
for a decision, since they overlap our contact tiles.

### Added
- From Gearslip: optional Shizuku support. It does the two one-time adb steps from the phone,
  records music without the screen sharing prompt, sends the map app's own voice to the car's
  directions channel, and opens any phone app on the car screen.
- From Gearslip: a Video quality setting (Light, Standard, High), lower bitrates, and a bitrate
  that drops while the phone is hot.
- From Gearslip: cable and wireless can each be switched off, and either can go first.
- From Gearslip: turn cues (an edge glow and a chime on the turn's side, off by default), a
  smaller turn card with bolder arrows, and the cluster's turn card on by default.
- From Gearslip: the Apps page can show a photo for day and night, and the weather is drawn live
  with animated icons.
- From Gearslip: a media app's own actions on its songs, such as Play next, can be run from the
  car.

### Changed
- From Gearslip: Setup is four pages with a step count, Back and Skip. Settings are rows on Home,
  with an App card for language, updates, permissions and about. Graphene Auto keeps its own
  header and card style.
- From Gearslip: car audio is one choice of three (Bluetooth, through Graphene Auto, or through
  Graphene Auto with Shizuku), saved for each car.
- Updates no longer install by themselves unless turned on, and automatic installs wait three
  days after a release.
- Translations of the strings taken from Gearslip come from its 0.5.2 release.

### Fixed
- Security, from Gearslip: only Graphene Auto holds the car template host permission; a fake USB
  attach is ignored; car apps get the GPS only with the location permission; an update must come
  from Graphene Auto's GitHub releases, match GitHub's checksum and carry the installed app's
  signature; logs name only a page's site, not its address.
- From Gearslip: music no longer cuts out on cars that ack in bulk or slowly, stops streaming after
  5 s of silence, pauses when a wireless car leaves, and the phone is no longer left muted after a
  crash.
- From Gearslip: wireless starts in seconds on cars that hang up an early call, and reconnects if
  Android ends the app mid-drive. A cable connection ends with a goodbye, and a car stuck in an
  earlier session is told it's over.
- From Gearslip: the newest frame always goes to the car, so taps and the map don't lag, and the
  car's screen is drawn at the stream's frame rate instead of the phone's 120.
- From Gearslip: fixes for specific cars (Mazda, Peugeot, Sony, Ford Transit, Citroën, Subaru,
  Open Headunit), stretched or asymmetric screens, and the Samsung S25 USB crash.
- From Gearslip: the steering wheel's hang-up button ends a call in progress.

## 0.3.1-alpha (2026-12-09)

Still on Gearslip 0.4.0-alpha.

### Changed
- A message popup stays on the car screen for 10 s, and the log says what happened to each
  notification.

### Fixed
- In cars that pipe the phone's audio, car audio is asked for before Graphene Auto steps
  aside.
- The last media app starts playing on its own only when a car is connected.

## 0.3.0-alpha (2026-11-24)

Brings in Gearslip 0.4.0-alpha.

### Added
- A Colours setting next to App theme: Material You colours from the wallpaper (the default),
  or Graphene Auto's own palette. It applies to the phone and the car screen.
- A new icon of its own, a graphene hexagon, replacing Gearslip's gear. The "Works with" mark
  uses it too.

### Changed
- Home's cards share one style: a failure shows as a red dot and a warning as an amber sign.
  Debug builds tag their version in yellow instead of colouring the whole header.

### Fixed
- A music app that can't play until its screen has been opened once (Metrolist) gets opened
  on the phone after its first failure, and Play is pressed again.

## 0.2.0 (2026-11-21)

Brings in Gearslip 0.4.0-alpha.

### Added
- Call someone in one tap from the car: add up to 8 contacts under Car › Apps on the phone, and
  each gets a tile in the Phone group of the car's app menu, which can be pinned to the nav bar.
- Cars that turn Bluetooth music off while Android Auto runs get their music through Graphene
  Auto, remembered per car.
- A call rings on the car, with its answer button, even when another app holds the
  call-screening role; a mute set on the phone's call screen shows on the car.
- From Gearslip: a car web browser with ad blocking, a map behind place lists, any app as a
  music app or messenger, one navigation card with lanes, recent calls, hourly weather, and the
  car audio choice under Settings.

### Fixed
- A car that presses Play right after connecting (Renault R-Link 2) no longer ends the session.
- The audio capture consent is asked while Graphene Auto is in front, so the drive isn't silent.
- Music comes back on the car speakers when it resumes after the car took them (radio).
- A ringing call can be declined from the car even after call screening.
- The session stops when the car ends it, and the car's touches are handled in order.
- Hiding an app also unpins it from the nav bar; SimpMusic's dead Browse tile is gone.
- From Gearslip: the phone's Bluetooth address is asked for on the phone and sent as soon as
  the car connects; screen sharing and audio capture stop when the car leaves; music reaches
  cars that acknowledge audio slowly; a car that hangs up during setup gets a shorter request
  next time; video restarts when the car changes its screen layout.

### Not taken from Gearslip
- The usage notes and their privacy policy, Weblate links, and the version read from git tags.
- 32-bit ARM and x86_64 builds: Graphene Auto stays arm64 only.

## 0.1.0 (2026-11-06)

The fork: Graphene Auto starts from [Gearslip](https://github.com/twinksoftware/Gearslip)
0.3.40-alpha.

### Changed
- Renamed to Graphene Auto, with its own package name, `io.github.psychobarge.grapheneauto`.
  It keeps none of Gearslip's settings. Both apps define the same car permission, so Android
  installs only one of them at a time: uninstall Gearslip first.
- The voice assistant answers to "hey Graphene Auto" and "quit Graphene Auto".
- Update checks look at this repository's releases, and are off by default.
- Links to the source code, release notes, and car list point to this repository.

### Removed
- Usage notes: the opt-in statistics, their setup page, their Settings section, and the
  "it worked with your car" card. Nothing is sent to a statistics server.
- Donation links and the donation prompt.
- Links to Gearslip's Matrix room and Weblate translations.
- The contributor license agreement and the commercial license notice, which belong to
  Twink Software LLC.
