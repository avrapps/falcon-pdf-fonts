# falcon-pdf-fonts

Fallback fonts that **Falcon PDF** downloads on demand for **Edit > Text**.

When a user types a character the PDF's own font can't draw (for example a Cyrillic or
Polish letter in a document whose embedded font was trimmed to Latin), the app tries, in order:

1. the PDF's own font,
2. a standard PDF font (Helvetica / Times / Courier; Western European characters only),
3. a font installed on the device, if its licence allows embedding,
4. **a face from this repo**, downloaded once and cached.

The chosen face is embedded in the edited PDF, so the document looks the same everywhere.
Design: `PDFViewer/docs/tasks/edit-text-rebuild.md` (§2.3) in the main app repo.

## Contents

```
v1/manifest.json        face index: id, file, bytes, sha256, family, familyClass,
                        weight, italic, fsType, license, Unicode coverage ranges
v1/<face-id>.ttf|.otf   the font files (TrueType or OpenType/CFF)
tools/build_manifest.py regenerates v1/manifest.json from the font files
LICENSE                 SIL Open Font License 1.1 (Liberation fonts)
LICENSE-Noto            SIL Open Font License 1.1 (Noto fonts)
```

`v<N>/` is the manifest **schema** version. **v1** = Liberation only (TrueType), read by app
versions that embed whole TrueType programs. **v2** = Liberation + Noto for every script,
including OpenType/CFF faces; read by app versions that subset through libfalconpdf and shape
complex scripts. Older apps never see v2, so they can't pick a face they would mis-embed. The app pins its schema version, reads
`v<N>/manifest.json`, picks a face by `familyClass` / `weight` / `italic` / `coverage`,
downloads it and checks `sha256`.

### Faces

**Liberation 2.1.5**: Sans, Serif and Mono, each in Regular, Bold, Italic and Bold Italic
(12 faces, ~0.3–0.4 MB each). Liberation has the same character widths as Arial/Helvetica,
Times New Roman and Courier New, so edited paragraphs wrap like the originals. Coverage:
Latin (including Central European and Vietnamese), Greek, Cyrillic.

**Noto (Regular), v2 only**, one face per script, so every script the app supports has a font on
every platform (iOS has no system fonts to fall back on; macOS's Arial Unicode lacks the
layout rules for several Indic scripts and Tibetan). The app embeds only the glyphs used and
shapes complex scripts itself, so the face sizes don't reach the PDFs:

| Script(s) | Face | Size |
|---|---|---|
| Armenian, Georgian, Hebrew, Arabic, Syriac, Thaana, N'Ko, Ethiopic | `noto-sans-<script>-regular.ttf` | 27–380 KB |
| Devanagari, Bengali, Gurmukhi, Gujarati, Oriya, Tamil, Telugu, Kannada, Malayalam, Sinhala | `noto-sans-<script>-regular.ttf` | 55–245 KB |
| Thai, Lao, Myanmar, Khmer | `noto-sans-<script>-regular.ttf` | 35–195 KB |
| Tibetan | `noto-serif-tibetan-regular.ttf` (no Sans design exists) | 600 KB |
| Japanese, Korean, Simplified and Traditional Chinese | `noto-sans-{jp,kr,sc,tc}-regular.otf` (Noto Sans CJK region subsets, CFF) | 4.5–8.3 MB |

Bold and italic are synthesised by the app when a face lacks them.

## How the app downloads

Through the jsDelivr CDN, pinned to a tag (same pattern as `falcon-pdf-strings`):

```
https://cdn.jsdelivr.net/gh/avrapps/falcon-pdf-fonts@<tag>/v1/manifest.json
https://cdn.jsdelivr.net/gh/avrapps/falcon-pdf-fonts@<tag>/v1/<file>
```

## Updating

1. Add or replace `.ttf` / `.otf` files in `v2/` (TrueType or CFF outlines; licence must allow embedding).
   Leave `v1/` alone: it serves older app versions.
2. `python3 tools/build_manifest.py --schema 2` (it refuses fonts whose licence flag forbids embedding).
3. Commit on a branch, open a PR, merge, then move the release tag the app pins.

## Licence

The fonts are licensed under the **SIL Open Font License 1.1** (see `LICENSE` for Liberation,
`LICENSE-Noto` for Noto; sources: github.com/notofonts, unmodified).
"Liberation" is a Reserved Font Name: the files are redistributed unmodified. Embedding
them in documents is permitted by the OFL.
