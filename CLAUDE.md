# app-shell: context

This is the **starter** for every new app (the `make-an-app` skill in
`~/.claude/skills/make-an-app` points here). A change here changes every
future app, so keep it generic: no app-specific features, only the core in the
skill's `references/checklist.md`. Read that checklist and
`references/lessons.md` before changing an area.

- `lib/config.dart` is the only per-app file in `lib/`; `tool/new_app.py`
  renames everything else. If you add a file that names the app, add it to the
  script's replacements and re-test the script on a copy.
- `lib/core/` = the standard (auth, lock, update, errors, tour, notifications,
  undo (every data change goes through `UndoStack.run`), diagnostics, report, export, home widgets). `lib/ui/` = screens.
  The example feature is `items`.
- Keep green: `flutter analyze`, `flutter test`, `firestore-tests`, `server`
  pytest. CI runs all four.
- Decisions already made (2026-10-15, don't re-ask): Flutter; Firebase Spark +
  homelab server when needed (it replaced the Pi, 2026-12-11); Android + Web +
  Windows; Hebrew RTL, light + dark; Google sign-in + opt-in fingerprint; silent updates from GitHub Releases;
  tag-triggered releases; prerelease → promote (patient zero).
- Firebase packages are pinned to firebase_core 5 / auth 7 (2026-12-24; all three
  platforms build, not yet run against a real project). After changing a pin:
  match the version in `web/firebase-messaging-sw.js` to `firebase_core_web`'s
  `firebase_sdk_version.dart`, and delete `build/windows` and `build/firebase_*`,
  `build/cloud_firestore`: the old C++ SDK and Kotlin caches break the build.
- The Kotlin Gradle Plugin warning now names only `home_widget`.
