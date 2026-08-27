---
name: midi-to-score
description: Convert MIDI files into 五线谱 (staff notation) and 简谱 (numbered notation), and export both as PDF and PNG images, with lyrics aligned to notes. Use when the user wants to print/share sheet music derived from a MIDI file — especially when the song has Chinese lyrics, or when both Western staff and numbered jianpu notation are needed for learners/performers.
---

# Midi to Score

Render a `.mid` / `.midi` file as printable sheet music: 五线谱 (Western staff) + 简谱 (numbered/jianpu), exported as PDF and PNG. Lyrics from the MIDI (or supplied externally) are aligned under each note.

## When to use

- The user has a MIDI file and wants a printable score (PDF + PNG).
- The user asks for "五线谱", "简谱", "numbered notation", "jianpu", "工尺谱", or just "turn this MIDI into sheet music".
- Chinese (or any CJK) lyrics need to be displayed and aligned with the notes.
- The user wants both Western and numbered notation side-by-side / as separate files.

## When NOT to use

- The user only wants to play/preview the MIDI (use a media player or DAW).
- The user has only an MP3 / WAV (no MIDI): run a music-transcription tool first.
- High-end engraving with sophisticated layout / system breaks / part extraction is required — that's MuseScore/Lilypond territory; this skill renders simple, clean scores, not full engraving.

## Pipeline at a glance

```
MIDI  ─►  music21 (parse + lyrics)
        │
        ├─► staff_render.py  ─►  MusicXML  ─►  verovio SVG  ─►  Edge headless  ─►  PNG + PDF
        │
        └─► jianpu_render.py  ─►  Pillow draw ─► PNG ─► PDF
```

- **五线谱** path uses Verovio (open-source engraving toolkit) + Microsoft Edge headless (preinstalled on Windows 10/11) for crisp SVG → PNG/PDF rasterization. Edge has full CJK font support.
- **简谱** path is a self-contained Pillow renderer (numbered digits + octave dots + duration underlines + lyrics). No browser needed.
- Both paths support lyrics from the MIDI file or from an external `--lyrics` / `--lyrics-file` text.

## Quick start

The skill lives at `~/.workbuddy/skills/midi-to-score/` (this directory) and is exposed via a single CLI script:

```bash
python ~/.workbuddy/skills/midi-to-score/scripts/midi2score.py all song.mid \
    -o ./out --title "我的歌" --lyrics "歌词一行 歌词二行"
```

Subcommands:

| Subcommand | Purpose |
|---|---|
| `parse`  | Print MIDI summary (parts, notes, lyric syllables) as JSON |
| `staff`  | Render only 五线谱 |
| `jianpu` | Render only 简谱 |
| `all`    | Render both (default for most user requests) |

Common options (all subcommands):

| Flag | Meaning |
|---|---|
| `-o / --outdir DIR` | Output directory (default: current) |
| `-n / --name BASE`  | Output filename stem (default: MIDI stem) |
| `--title "..."`     | Override the score title |
| `--key "C"` / `"Am"`| Force key signature |
| `--lyrics "..."`    | Inline lyric text (used only if MIDI has no lyrics) |
| `--lyrics-file PATH`| Read lyrics from UTF-8 file instead |

`staff` / `all` extra:

| `--engine auto\|edge\|muse` | Renderer. `auto` uses Edge, falls back to MuseScore if installed |

`jianpu` / `all` extra:

| `--page-width PX`         | PNG page width (default 1600) |
| `--measures-per-line N`   | Force N measures per line (0 = auto) |

## Lyrics alignment rules

1. If the MIDI has embedded lyrics (via lyrics events / track metadata), they are used as-is. The `staff` path passes them through MusicXML; the `jianpu` path reads them from `note.lyric`.
2. If you supply `--lyrics` or `--lyrics-file`, they are only used when the MIDI has no embedded lyrics (so you don't overwrite good data).
   - Workaround: if you want to override, pre-process the MIDI to strip lyrics, or use a MIDI editor.
3. **Syllable splitting** for external lyrics:
   - Chinese: one character per syllable.
   - Latin words split on spaces and hyphens (`Twinkle-Twinkle` → 2 syllables).
   - Underscores in a syllable are melisma markers (`shine__` → syllable "shine" + 2 held notes).
4. If the note count exceeds the syllable count, extra notes are kept in the score but rendered without a lyric (silently continued). If notes are fewer than syllables, extra syllables are concatenated onto the last note.

## Output files

For input `song.mid` and `-n mysong`:

```
mysong_staff.pdf       ← 五线谱 PDF (vector, all pages)
mysong_staff_page1.png ← 五线谱 PNG (cropped to content, page 1; multi-page if score spans)
mysong_jianpu.png      ← 简谱 PNG (single image, auto-paginated if long)
mysong_jianpu.pdf      ← 简谱 PDF (single image embedded, or multi-page for long scores)
```

## Environment

The skill expects (all pre-installed in the WorkBuddy managed Python venv at `~/.workbuddy/binaries/python/envs/default/`):

- Python 3.13 with: `music21`, `verovio`, `pillow` (`PIL`).
- Microsoft Edge for the staff PDF/PNG path (preinstalled on Windows 10/11). Edge is auto-detected from `Program Files (x86)`, `Program Files`, or `%LOCALAPPDATA%`.
- (Optional) MuseScore 3 or 4 — fallback renderer if Edge is unavailable. If found, `--engine auto` falls back to it automatically.

To install dependencies on a fresh venv:
```bash
~/.workbuddy/binaries/python/envs/default/bin/python -m pip install music21 verovio pillow
```

## Files in this skill

```
midi-to-score/
├── SKILL.md           ← this file
└── scripts/
    ├── midi2score.py  ← CLI entrypoint (parse / staff / jianpu / all)
    ├── staff_render.py← Verovio + Edge pipeline for 五线谱
    └── jianpu_render.py← Pillow-based 简谱 renderer
```

## Known limitations

- **Single-voice melody by default.** Multi-part MIDIs: the part with the most notes (and lyrics if any) is picked; other parts are dropped. For full multi-voice engraving, use MuseScore.
- **No MIDI-to-MusicXML re-quantization.** Quarter notes that should be held half notes (because the source MIDI encodes them as note + rest) are rendered as two separate tokens. If your input was created from a quantize-imperfect source, run it through a MIDI editor first.
- **Tiny rests may look crowded.** Two consecutive 8th-rests render back-to-back; this is correct but visually busy.
- **Edge headless `--headless=new` screenshot mode** requires Edge ≥ 110 (preinstalled on recent Windows 10/11).
- **No support for chord symbols / Roman numeral analysis / lyrics-on-multiple-staves.** This is a single-voice lead-sheet renderer.

## Examples

Render a full song with custom lyrics:
```bash
python midi2score.py all ./happy_birthday.mid \
    -o ./scores --title "生日快乐" \
    --lyrics "祝你生日快乐 祝你生日快乐"
```

Force key signature to A minor:
```bash
python midi2score.py all song.mid --key Am -o ./scores
```

Inspect a MIDI before committing to a long render:
```bash
python midi2score.py parse song.mid | jq .
```

Render only the 五线谱 to PNG with explicit MuseScore fallback:
```bash
python midi2score.py staff song.mid -o ./scores --engine muse
```
