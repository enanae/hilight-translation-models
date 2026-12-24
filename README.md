# hilight translation models

Data files for [hilight](https://github.com/enanae/hilight), a web app for reading epub books in a language you are learning. hilight can translate the sentence a word is in, on the reader's own device. This repository holds the translation models it downloads for that, one folder per language pair, served through GitHub Pages. Every language hilight supports has a model into English here, and English has a model into Norwegian Bokmål. It contains no code.

## Whose work this is

The models were made by Mozilla and its partners in the Bergamot project, for the translation feature in Firefox. They are not the work of the hilight project. They are copied here unchanged, so that hilight does not depend on Mozilla's servers.

- Source: Mozilla's Remote Settings collection `translations-models`, the same files Firefox downloads. Each file was checked against the SHA-256 hash in Mozilla's record when it was fetched. The Indonesian and Ukrainian models were taken on 24 December 2026 from Mozilla's own storage of the same releases (`moz-fx-translations-data--303e-prod-translations-data`, on storage.googleapis.com); there the record gives a hash for the model file, which matched.
- Project: [mozilla/translations](https://github.com/mozilla/translations) (training and engine) and [mozilla/firefox-translations-models](https://github.com/mozilla/firefox-translations-models) (the models' earlier home).
- Licence: Mozilla Public License 2.0, the licence of the repository the models were published in. The full text is in [LICENSE](LICENSE).

If you are from Mozilla and would prefer that these files not be mirrored here, open an issue on this repository and they will be removed.

## What is here

| Folder | Translates |
|---|---|
| `esen` | Spanish to English |
| `fren` | French to English |
| `deen` | German to English |
| `nben` | Norwegian Bokmål to English |
| `aren` | Arabic to English |
| `jaen` | Japanese to English |
| `koen` | Korean to English |
| `zhen` | Chinese (Simplified) to English |
| `iten` | Italian to English |
| `pten` | Portuguese to English |
| `nlen` | Dutch to English |
| `sven` | Swedish to English |
| `daen` | Danish to English |
| `fien` | Finnish to English |
| `plen` | Polish to English |
| `ruen` | Russian to English |
| `tren` | Turkish to English |
| `hien` | Hindi to English |
| `then` | Thai to English |
| `vien` | Vietnamese to English |
| `iden` | Indonesian to English |
| `uken` | Ukrainian to English |
| `ennb` | English to Norwegian Bokmål |

Each folder has a model, a lexical shortlist and one or two vocabulary files. The app's table of file names, sizes and hashes is `src/translate/models.json` in the hilight repository, and `scripts/fetch-translation-models.mjs` there fetches these files from Mozilla's source.
