# Translation Files

This page explains how TradeShuffler translation files are maintained in the repository.

## 1. Location and file naming

New language files must be placed here:

- `common/src/main/resources/assets/tradeshuffler/lang/`

File naming convention:

- `<minecraft_language_code>.json`
- use **lowercase** filenames in the repository (for example `de_de.json`, `fr_fr.json`)

Important: the filename must match the Minecraft language code exactly.

## 2. Contribution workflow for a new language

1. Create a new file, for example `fr_fr.json`.
2. Copy the structure from `en_us.json` (same keys, same order).
3. Translate values only; do not rename keys.
4. Validate JSON syntax (valid JSON, UTF-8).
5. Add the file to your repository contribution.

## 3. How language mapping works in game

TradeShuffler uses Minecraft translations (`Component.translatable(...)`).

This means:

- If the player uses `fr_fr` and `fr_fr.json` exists, texts are resolved from `fr_fr.json` automatically.
- If keys are missing, normal Minecraft fallback applies (typically `en_us`, or the raw key when no translation is available).

## 4. Language codes (selection)

The following list contains common language codes used in contributions.

### 4.1 Common standard languages

| Language              | Minecraft code | Filename     |
| --------------------- | -------------- | ------------ |
| English (US)          | `en_us`        | `en_us.json` |
| English (UK)          | `en_gb`        | `en_gb.json` |
| German                | `de_de`        | `de_de.json` |
| French                | `fr_fr`        | `fr_fr.json` |
| Spanish (ES)          | `es_es`        | `es_es.json` |
| Spanish (MX)          | `es_mx`        | `es_mx.json` |
| Portuguese (BR)       | `pt_br`        | `pt_br.json` |
| Italian               | `it_it`        | `it_it.json` |
| Dutch                 | `nl_nl`        | `nl_nl.json` |
| Polish                | `pl_pl`        | `pl_pl.json` |
| Czech                 | `cs_cz`        | `cs_cz.json` |
| Hungarian             | `hu_hu`        | `hu_hu.json` |
| Turkish               | `tr_tr`        | `tr_tr.json` |
| Russian               | `ru_ru`        | `ru_ru.json` |
| Ukrainian             | `uk_ua`        | `uk_ua.json` |
| Japanese              | `ja_jp`        | `ja_jp.json` |
| Korean                | `ko_kr`        | `ko_kr.json` |
| Chinese (Simplified)  | `zh_cn`        | `zh_cn.json` |
| Chinese (Traditional) | `zh_tw`        | `zh_tw.json` |

### 4.2 Known special/fun languages

| Language              | Minecraft code | Filename      |
| --------------------- | -------------- | ------------- |
| Pirate Speak          | `en_pt`        | `en_pt.json`  |
| English (Upside Down) | `en_ud`        | `en_ud.json`  |
| LOLCAT                | `lol_us`       | `lol_us.json` |

## 5. Unusual language codes

The same rule applies to unusual or community/fun languages:

- Do not guess the code.
- Use the exact code used by Minecraft.
- Name the file exactly as `<code>.json`.

If a code were `sxu_de`, the file would be `sxu_de.json`.

## 6. Source of truth when unsure

If you are unsure about a language code:

- Verify the exact code in Minecraft's language list.
- Or copy the code from a known working language pack.

For repository contributions, only add codes that match the actual Minecraft language code.
