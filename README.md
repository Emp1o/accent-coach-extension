# OrfoDragon browser extension

A Manifest V3 Chrome / Chromium extension, **OrfoDragon: EGE trainer** (ОрфоДракон: тренажёр ЕГЭ), for Russian-language exam prep: word stress (ударения), punctuation, spaced-repetition flashcards, an EGE (ЕГЭ) test mode, statistics, dictionary import, and game-like progress (XP, a boss, a daily chest).

The in-repo `extension/manifest.json` reports version `2.1.0`. The [product landing](https://emp1o.github.io/accent-coach-site/) currently links to a GitHub Release asset named `v3.0`. Short name in the manifest: ОрфоДракон. Homepage: `https://emp1o.github.io/accent-coach-site/`.

## What it does

The built-in guide (`extension/guide.html`) describes these functions:

1. **Main popup** — quick actions: open the trainer, start a session, launch EGE mode, view cards, export the dictionary, open settings.
2. **Stress** — look up a word and save the result to cards. Manual edits may change only a vowel.
3. **Commas** — enter a sentence and insert commas. If you correct the answer by hand, you can add your own rule to review later.
4. **Flashcards** — review stress and punctuation items. "I remember" strengthens progress; "I don't remember" returns the card to weak spots.
5. **Weak spots** — cards with more mistakes over the past week are shown first; otherwise the regular review queue is used.
6. **EGE mode** — a timed test. After it finishes, a results page shows the number of correct answers, XP, and damage dealt to the boss.
7. **Error boss** — the same boss is used in the trainer, cards, training, and EGE results. Its health is stored in the profile and decreases on correct answers.
8. **Chest** — opens after the daily goal is met, with an animation and a reward notification.
9. **Import and export** — export saves only the card dictionary. XP, achievements, leagues, statistics, and boss progress are not imported or exported.
10. **PDF import for stress** — in settings, import a PDF with words in a column. Stress is marked by a capital vowel (for example, `звонИт`, `красИвее`, `тОрты`). The PDF must contain selectable Cyrillic text; image-only scans are not read.
11. **PDF import for commas** — each sentence is written with the correct commas on its own line. The card first shows the sentence without commas, then the correct version. Again, selectable Cyrillic text is required; scans without OCR are not read.
12. **Settings** — review intervals, daily goal, session size, interface text size (default 1), auto-archiving, import/export, and the selected skin.

A content script can replace the current text selection in inputs, textareas, or `contenteditable` fields when the background worker sends a result.

Local data files shipped with the extension:

- `extension/data/ege_words.json`
- `extension/data/local_dictionary.json`

Permissions in the manifest: `contextMenus`, `storage`, `alarms`, `notifications`. `host_permissions` is empty. Cards, settings, review history, and training results are stored in the browser (see the [privacy policy](https://emp1o.github.io/accent-coach-site/privacy.html) on the landing site).

## Layout

```
├── extension/                 # unpacked extension root (load this folder in the browser)
│   ├── manifest.json          # Manifest V3
│   ├── popup.html / popup.js  # main popup
│   ├── sw.js                  # service worker
│   ├── content.js             # selection replace on web pages
│   ├── options.html / options.js
│   ├── cards, training, review, reminder, results pages
│   ├── ege_exam / ege_results pages
│   ├── guide.html             # in-extension manual
│   └── data/                  # bundled dictionaries
├── scripts/
│   ├── parse_wiktionary_dump.py   # extract a Russian stress dictionary from a Wiktionary XML dump
│   ├── merge_dictionaries.py      # merge .json / .tsv / .csv / .txt dictionaries into one JSON file
│   └── export_dictionary.py       # download a dictionary from an HTTP API to a local JSON file
└── docker-compose.yml         # defines an `api` service from ./api on port 8001:8000
```

`docker-compose.yml` builds a service from `./api`, but that `api/` directory is not present in this repository. `scripts/export_dictionary.py` talks to an HTTP API (`GET {api}/export/dictionary`). Those pieces look leftover or incomplete; the extension itself runs locally from the `extension/` folder.

## How to load the extension

The public install path described on the landing is a GitHub Release zip, loaded unpacked:

1. Download the release (or clone this repository).
2. Unpack the archive if needed.
3. In Google Chrome open `chrome://extensions`, or in Yandex Browser open `browser://extensions`.
4. Turn on Developer mode.
5. Click Load unpacked and choose the `extension` folder.

There is no npm or Python install step for using the extension. The scripts under `scripts/` are optional utilities for building dictionaries:

```bash
python scripts/parse_wiktionary_dump.py --dump path/to/wiktionary.xml --out dictionary.json
python scripts/merge_dictionaries.py --out merged.json source1.json source2.tsv
python scripts/export_dictionary.py --api http://localhost:8000 --out dictionary.json
```

The last command needs a running API; this repository does not include that service.

## Related repositories

- Landing and user manual: [accent-coach-site](https://github.com/Emp1o/accent-coach-site)
- Desktop app with a related trainer: [Orfodragon_app](https://github.com/Emp1o/Orfodragon_app)
