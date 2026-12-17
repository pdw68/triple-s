# Triple-S (Simple Solo System)

**Open the app: <https://pdw68.github.io/triple-s/>**

Version 1.0

A play aid for solo roleplaying with the Triple-S procedure: Yes/No and How oracles,
the Twist Die, Tension and the Scene Test, twists, spark tables, card decks, lists,
clocks, progress tracks, factions, and a session log that exports as Markdown.

**Dice:** use *App dice* to let Triple-S roll, or *My dice* to roll physical dice and
tap in each result. The log marks physical rolls with a small dot.

**Your data:** campaigns are saved in your browser on each device (with daily
"Earlier versions" copies), never in this repository. Use **Campaign → Export all
campaigns** regularly for backups, and Export/Import to move campaigns between devices.

**Sync:** in Settings → Sync, paste a GitHub token with only the *gist* permission
(the same token on each device). Campaigns then stay in step between your Mac and
iPhone through a secret gist named `triple-s.json`.

**Decks:** card images are copied into your browser, so you import each deck once per
device. In the same browser, Triple-S and the Decks app share one deck library.

**Updating:** upload the changed files to this repository (Add file → Upload files),
and raise `CACHE` in `sw.js` and `VER` in `index.html`. Make sure `sw.js` is not empty after editing. Open the app while online and
the new version loads automatically.

Fonts: Alegreya and Alegreya Sans by Juan Pablo del Peral (Huerta Tipográfica),
SIL Open Font License 1.1. See FONT-LICENSE.txt.
