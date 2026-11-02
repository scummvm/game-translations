# games_translation
Translations of games supported by ScummVM

This branch is for Hollywood Monsters (Hollywood engine).

`hollywood.pot` is the translation template. `en.po` contains the reviewed English
fan translation by Nikos Daskos (ShinjiGR), used with permission and attribution.
English is the source language for translations in this branch.

Game record IDs are stored in `msgctxt`, English source text in `msgid`, and
translations in `msgstr`, following the Orion Burger branch. Three intentionally
empty game records are omitted.

Preserve leading spaces, tabs and vertical tabs. Small records allow 40 game-font
bytes; large records allow 320. The engine currently accepts printable ASCII and
curly double quotes, plus tabs and vertical tabs.

The engine currently uses record IDs as `msgid`. When importing these catalogs
into `engines/hollywood/monsters/po/`, map `msgctxt` back to `msgid` and retain
`msgstr`; do not copy these files directly into the engine's PO directory.
