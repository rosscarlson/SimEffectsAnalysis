# SimEffects Analysis

An app made from Daisy's App's program with only its SimEffects and Video modules, laid out its own way (README.md:
what's in it, the files here, how a layout change and a release go). **All code is in Daisy's App**
(`D:\OneDrive\Code\Windows\DaisysApp`, rosscarlson/DaisysApp; its CLAUDE.md and the modules' READMEs): this
repository holds only `product.json` (name, version, layout), `daisysapp.ref`, the icon, CHANGELOG, the build and the
release workflow.

## Rules

- **Release only when the user asks for a SimEffects Analysis release.** A Daisy's App release never releases this,
  nor does this release Daisy's App. Version: `product.json`, 3 parts.
- **A layout change** (which tabs, what's hidden, Settings' cards): first `product.json` if a key covers it. Else a
  switch in Daisy's App's code, off in Daisy's App and on only when this product asks
  (`AppPaths.Product?.Hides("Module/Part")`, `Shows`/`Makes`, `Game`…; Daisy's App's `products/README.md` lists
  them), committed and pushed to Daisy's App's main, then `daisysapp.ref` set to that commit. Every change goes in
  CHANGELOG.md under **Next**.
- Working on Daisy's App's code: follow its CLAUDE.md (never stop DaisysApp.exe; its checkout at
  `D:\OneDrive\Code\Windows\DaisysApp` is behind origin with another session's uncommitted work: work in a fresh
  worktree of origin/main under `%LOCALAPPDATA%\Temp`, stage files by name; temp files only in `%LOCALAPPDATA%\Temp`,
  never `D:\Temp`).
- **Testing:** the user's installed copy (`C:\Program Files\SimEffects Analysis`) may be running: don't stop it. Copy
  the built program folder (`%LOCALAPPDATA%\Temp\sea-build\artifacts\publish-SimEffectsAnalysis`) to
  `%LOCALAPPDATA%\Temp\SeaTest`, rename the exe `SeaTest.exe` (its own settings in `%APPDATA%\SeaTest`), run it, check
  by UIA and PrintWindow screenshots (no keys or clicks), then stop it and delete `%APPDATA%\SeaTest`,
  `%LOCALAPPDATA%\SeaTest` and the copy.
- **UI text:** labels and short tooltips only; no "Daisy's App" anywhere the user sees (Core's `Loc` swaps in the title).

## Release

1. `product.json` Version raised; CHANGELOG's **Next** renamed to it; `daisysapp.ref` = the Daisy's App commit
   (on its origin/main); commit and push here.
2. `git tag v<Version>; git push origin v<Version>`; `gh run watch` the Release run; give the user the release link.
3. **The bridge (done at 0.3.0):** 0.2.0–0.2.1 read Daisy's App's repository (tags `sea-v*`), so 0.3.0's installer
   is there too (`gh release create sea-v0.3.0 <exe> -R rosscarlson/DaisysApp --latest=false`). From 0.3.0 on it reads
   only this repository (app.json `Repo`); repeat only if someone is still on 0.2.x.

## Session notes

- **History:** asked 2026-11-19 (from the wrapper idea: SimEffects + Video as its own app, the orange ForzaLeaderBoard
  icon, its own installer, settings, updater and version; no visible "Daisy's App"). 0.2.0 and 0.2.1 released from
  Daisy's App's repo (`products/SimEffectsAnalysis`, workflow `release-product.yml`, tags `sea-v*`, never latest).
  0.2.1: tabs Analysis | Overlays | Recording | Settings; Mini Mirror and the FPS Overlay gone (Video's Overlay made
  hidden: Recording needs its service); Forza Horizon only (`SimProfiles.OnlyGame`); no setup tool picker; General
  without Save/Load, Modules, Audio, Storage.
- **Moved here 2026-11-19** (the user: the layout will differ enough to keep apart; module code stays in Daisy's App).
  Daisy's App: `build.ps1 -Product <folder>`, app.json `Repo` read by `UpdateService.Releases`, `Hide` list
  (`ProductInfo.Hides`). Next release (0.2.2) has: no Known Tracks card, no Current Location (compass) button.
- **0.3.0** (asked 2026-11-19): tabs Analysis | Recording | Overlays; Settings on one page (`Settings` key; the user's
  order: Startup | Updates; ForzaLeaderBoard | Appearance | Notifications | Language; Recording | Analysis + YouTube;
  Shortcuts and Files below, kept though not named); the ForzaLeaderBoard account card (Core `SettingsCards`, no Port:
  `SharePort` hidden, the one set used), asked once on the first run (`Ask`, AnalysisSettings.AccountAsked); Share
  Manager's Account button gone; no FPS overlay, tray items, benchmarks or history (`Hide`); Left Foot Braking on
  by default (Daisy's App too, from its next release). The user wrote "forzaleaderboards.com": the built-in
  www.forzaleaderboard.com kept.
- **0.3.1** (asked 2026-11-19): the Profiles tab's Forza Horizon settings as the card `SimEffects/Profiles/Game`
  ("Forza Horizon Settings", row 3's third column); port 8000 (the user: 8001 was their own, 8000 is the standard;
  `ProductPort8000` moves it once); overlays unticked at first (`ProductUnticked`, once). Also brought 4.18.9's tracks.
- **Decisions:** same program renamed, self-contained, modules beside it; virtual webcam left out (registered under
  Daisy's App's name and CLSID: two installs would break each other); settings `%APPDATA%\SimEffectsAnalysis`.
- **0.3.2** (asked 2026-11-19): YouTube's client boxes gone (Core `YouTube.OwnClientOffered`: a product with the
  app's client uses only it); `YOUTUBE_CLIENT` set here from Daisy's App's installed exe's `YouTubeClient` metadata.
- **0.3.3** (asked 2026-11-20): Recording's game-only sound (Video `ProcessAudio`, Windows' process loopback; tested:
  activation and an audio track, not with Forza); Recording's game first (Core `ScreenRecordings.Game` from
  SimEffects' profile, `GamingSettings.ProductGame`), `Hide` Performance / Cameras / Notes; Settings' `Title=A+B`
  joined cards (Accounts, General); Shortcuts a card, none set (`ProductGameSet` cleared the defaults once).
  The user saw YouTube's OAuth boxes in my test screenshot: local builds have no `YOUTUBE_CLIENT`; releases do.
- **0.4.0** (asked 2026-11-20): `Hide` `SimEffects/Analysis/Sessions` (Analysis' `UploadsView`: Race Videos, the
  account, Uploads with right-click Retry; `SessionsView` still made, not shown, to list and share; `SessionShares.Auto`
  forced on from the first run of it, `ShareQueue` waits for a sign-in); Settings without `SimEffects/Analysis`,
  `General=Startup+Updates+…` first row. Uploads' rows untested with real sessions (none on PLEX; the folder is
  shared with Daisy's App, so none were made).
- **0.4.1** (asked 2026-11-20, a friend's uploads failed at once with nothing in the log): YouTube uploads logged
  step by step in the app's log (Core `YouTube.Upload`/`Problem`/`Token`, `RaceUploads`, `RaceVideo`, `ShareQueue`,
  Retry); a product's modules write to its one log (Core `Log.OneLog`). Daisy's App 06ab77a. Closed 2026-11-23:
  YouTube uploads work (the user).
- **0.4.2** (asked 2026-11-23): Daisy's App 4.20.2 (971a45b): only whole races shared (cancelled or left ones not
  sent; one shared then left is taken off). Built and looked at: same layout (4.20.0's Recordings not shown).
- **0.5.0** (asked 2026-11-25): Daisy's App 4.21.15 (40c67c9): track ids and FH6 tracks (4.21.3–4.21.15), exact
  race times (4.21.2, 4.21.10), YouTube upload limits (4.20.3), Record overlays (4.21.11). Built and looked at: same layout.
- **0.6.0** (asked 2026-11-30): Daisy's App 4.26.3 (4ea52a7): Track Manager on the Uploads card (To Drive / Done),
  FH6 tracks by road, FH5 starts, car resets kept. Built and looked at (SeaTest, UIA): Track Manager opens, same layout.
- **0.6.1** (asked 2026-11-30): Daisy's App 4.26.4 (a958fcb): tab "Sessions" (`Tabs` `SimEffects/Analysis=Sessions`); no
  Recording tab (`Video/Recording` in `Hidden`, its Settings card kept); Record's options on Video Recording (`Hide`
  `Video/Recording/Record`, drop-downs 140 px); YouTube Sign In beside Upload; Delete after upload; Delete Incomplete
  Sessions; "App". Built and looked at (SeaTest, PrintWindow): Sessions and Settings.
- **0.6.2** (asked 2026-11-30): Daisy's App 4.26.5 (3dc65c4): Sessions only Uploads (account card gone); Video
  Recording's options on Settings' Recording card, renamed (Core `ScreenRecordings.ModuleOptions`); Settings one row of
  two stacked columns (`product.json`). Built and looked at (SeaTest): Sessions, Settings top and bottom.
- **Offered:** copying Daisy's App's laps over; code signing (Azure Trusted
  Signing) for the SmartScreen warning. Not tried yet: an update from an installed copy (0.2.1 → 0.3.0, through the bridge).
