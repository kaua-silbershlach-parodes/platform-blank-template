# Spoken language support (Platform Ticket 011)

Scope: human spoken languages, not programming languages. Reference scale: about 7,000 living languages and 159 scripts, with ISO 639-3 and BCP-47 codes per language.

## What every template gains

- Local language data in `data/`: one record per language with ISO 639-3 code, BCP-47 tag, English name, local name, script, countries, speaker count, and endangerment status. Data ships with the template; no network call is needed to list or search languages.
- Fuzzy search over the local data: search by language name, local name, country, region, or script, tolerant to missing accents and partial typing.
- SVG assets per language and script: flag and script marks as scalable vector files, referenced by language code.
- Voice coverage field per language: whether speech recognition and speech synthesis exist for that language, so a template never promises voice in a language without speech technology.
- Locale wiring: the selected language drives interface text, dates, numbers, and text direction (left-to-right or right-to-left) through the platform locale system.

## Use across the A Elite Estrangeira Institute

The layer belongs to the A Elite Estrangeira Institute platform as a whole: every module loads the same local language data, fuzzy search, and SVG assets, so spoken-language support is identical across the platform. Modules that work with aggregates by language, country, and script — Illuminati Dark Web Monitoring among them — run the fuzzy search over those aggregates offline. Credentials are never read; only aggregates and metadata enter the search.

## Rules

- Language data is data, not code: adding a language never requires a code change.
- Search works offline against the local data.
- A language without speech technology is listed honestly as text-only.
