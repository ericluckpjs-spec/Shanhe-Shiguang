# Shanhe Shiguang · 山河拾光

**Friends Edition · v0.14.0 · Windows 10/11 x64 · Chinese interface**

[简体中文](README.zh-CN.md) · [Changelog / 更新日志](CHANGELOG.md)

Shanhe Shiguang turns local photos into a map of your travels in China. Pick a province or city to revisit its albums, browse by year, or explore the same place across different trips. Photo selection and map rendering run on the user's computer.

**Source for private review.** The desktop application needs separate map layers, model weights and artwork. These files and the Windows installer are excluded. The source includes tests that run on synthetic photos.

[Download the full source archive](Shanhe-Shiguang-v0.14.0-source.zip) · 164 files · Extract the ZIP to preserve the project directories.

## How a trip takes shape

1. **Choose local photos.** A new library starts empty. Import one or more folders. The app compares the whole batch so the order of the folders does not decide which shot represents a scene.
2. **Pick a selection mode.** Keep landscapes only, or provide 5–10 distinct reference portraits to help find solo and group photos. The app strips metadata from reference copies and compares features in memory. You can review uncertain matches.
3. **Review the map.** Check dates and places, group related shots into stories and change album covers. A missing location can leave a photo in the album without lighting up a city.
4. **Keep your choices.** Changing preferences affects new imports. You can request another selection pass. Manual decisions take precedence.

## Read the code

| Source preview | Files |
| --- | ---: |
| [Desktop entry points](01-Desktop.md) | 4 |
| [Import, portrait matching and selection](02-Friends.md) | 7 |
| [Photo indexing and local storage](03-Library.md) | 11 |
| [Manual review and corrections](04-Review.md) | 8 |
| [Scenery, framing and duplicate detection](05-Selection.md) | 20 |
| [Trip grouping and locations](06-Places.md) | 12 |
| [Map, albums and landscape topics](07-Atlas.md) | 22 |
| [Travel awards and cover ranking](08-Awards.md) | 8 |
| [Originals, backups and migration](09-Storage.md) | 10 |
| [Vision models and topic classification](10-Vision.md) | 7 |
| [Photo library interface](11-Library-UI.md) | 3 |
| [Place and review interfaces](12-Review-UI.md) | 7 |
| [Map rendering and interaction](13-Map-UI.md) | 8 |
| [Albums and viewer](14-Album-UI.md) | 10 |
| [Medal gallery](15-Medals-UI.md) | 9 |
| [Automated tests](16-Tests.md) | 5 |
| [Dependencies, data sources and notices](17-References.md) | 10 |

Start at `friends.py`. The table follows a photo from import to display. Paths are relative to the source root.

| Question | Source files |
| --- | --- |
| How are independent libraries created? | `friends.py`, `m9/library.py` |
| How are edits and bursts compared? | `m9/selection.py`, `m1/variant.py` |
| How are passersby distinguished from a group portrait? | `m9/portrait.py`, `vision/detection.py` |
| How are capture locations and travel dates checked? | `m2/places.py`, `m2/visit_time.py` |
| How are trips grouped and shown? | `m3/stories.py`, `m3/ui/map.js` |
| What counts toward a travel award? | `m6/awards.py`, `m6/LANDMARKS.md` |
| How are originals and backups handled? | `m7/vault.py`, `m7/backup.py` |

Developer comments are in English, with Chinese explanations alongside key algorithm decisions. The interface, place names and user-facing messages remain in Simplified Chinese.

## Run the tests

Use Python 3.12 on Windows x64. From the extracted source root, run the following commands in PowerShell. The first installation needs a Python package source.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt -r requirements-desktop.txt
.\.venv\Scripts\python.exe -B -m unittest discover -s tests -p "test_m9_*.py" -v
```

Tests use temporary libraries and generated images. The suite skips tests that require missing models or geographic data. If you have matching local resources, set `SHANHE_TEST_RESOURCES` to their parent directory containing `.models` and `geo` before running the last command. This variable is used only by tests. See `m9/assets.py` for resource names and checksums.

## Scope and privacy

This snapshot includes the Friends Edition and the shared modules it uses. It excludes personal photos, reference portraits, databases, preferences, backups, the original repository history and hardware-specific source paths. Keep these files private when sharing changes. Full backups can contain reference portraits.

For invited reviewers only. Third-party notices are listed in `docs/M9_OFFLINE_NOTICES.txt`, `geo/NOTICE` and `vision/LICENSE-*.txt`. No public distribution license is granted here.

**SHA-256** · `57dc22a9ceae3077a7ed19b5f7664afb5b51e0effe83e9a1146c41a4d8e2d388`
