# AI Geek Documentary

A [Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that turns a story into a professionally edited **1080p evidence-board documentary video**, entirely in code.

One continuous camera glides over a map, a paper press wall, a scrapbook dossier or a chalk case board. Cards pin on, red strings connect the clues, typewritten tags type on, stamps slam down, and a vintage 2D silent-film insert covers the moment no photograph exists for — all timed to the spoken words of your voiceover.

```
story → voiceover script → MP4 (1080p, H.264/AAC, -14 LUFS)
```

## What it does

- **Topic discovery** in three sections: recent news, historical documentaries, UFO/UAP cases.
- **Any length** from 60 seconds to 20 minutes, with a word count calculated at ~140 words per minute.
- **Clean copy-paste voiceover script** — no timestamps, no beat markers.
- **Evidence-board rendering** with continuous camera moves, pinned cards, pixel-accurate red underlines, circles, strings and stamps (`board_engine.py`).
- **Vintage 2D silent-film inserts** with boiling ink lines, intertitles, grain, scratches, flicker and iris wipes (`vintage_engine.py`).
- **Synthesized score and SFX** — no downloads, no sample libraries (`sound_bed.py`).
- **Loudness-normalized delivery** at -14 LUFS with ducked music (`mix_and_mux.sh`).

## Requirements

- `ffmpeg` with `libx264` and `aac`
- Python 3 with `numpy` and `opencv-python`

```bash
pip install numpy opencv-python
```

`splice.sh` and `mix_and_mux.sh` are bash scripts; on Windows run them through Git Bash or WSL. Commands are written as `python3` — use `python` on Windows.

## Use it

1. Copy this folder into your agent's skills directory (or install it from this repository).
2. Say **"use this skill"**, or ask for a documentary, an evidence-board video, or to turn a voiceover into a documentary.
3. Pick a title, pick a length, approve the script, then upload your voiceover MP3.
4. The skill renders the film and hands back the MP4.

## Layout

```
SKILL.md                 the workflow: 4 stages, from topic to final MP4
references/style-guide.md  visual grammar, beat recipes, surfaces, vintage insert rules
references/engine-guide.md  how to edit the two engines and use the anchoring helpers
scripts/board_engine.py    evidence-board renderer + precision geometry helpers
scripts/vintage_engine.py  vintage 2D silent-film renderer
scripts/align_timing.py    sentence timing from silence detection (no Whisper needed)
scripts/sound_bed.py       synthesized drone, pulse, projector clatter, SFX
scripts/splice.sh          swap a frame range for the vintage insert
scripts/mix_and_mux.sh     duck music under voice, normalize to -14 LUFS, mux MP4
```

## Notes

- Both engines are complete worked examples: copy them into a project folder and edit the data blocks, keeping the rendering machinery intact.
- Anchoring is mathematical, never eyeballed — `card_anchor`, `make_paper_tracked`, `text_underline_world` and `text_circle_world` compute exact coordinates so underlines and circles land on the text.
- Keep violence non-graphic: flashes, smoke, silhouettes and intertitles instead of blood or wounds.
- Encode deliverables at CRF 24 so film grain does not inflate file size.

## License

MIT — see [LICENSE](LICENSE).
