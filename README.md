# Gedankenchronik — AI Philosophy Video Pipeline

**Gedankenchronik** is a German philosophy-duel video channel and the Python
pipeline behind it: verified historical wounds, two-voice scripts, generated
scenes, timed captions, GPU-accelerated rendering, quality gates and
multi-platform publishing preparation.

[![YouTube](https://img.shields.io/badge/YouTube-GEDANKENCHRONIK-red?style=for-the-badge&logo=youtube)](https://youtube.com/@GEDANKENCHRONIK)
[![Facebook](https://img.shields.io/badge/Facebook-Gedankenchronik-blue?style=for-the-badge&logo=facebook)](https://facebook.com/gedankenchronik)
[![TikTok](https://img.shields.io/badge/TikTok-gedankenchronik-black?style=for-the-badge&logo=tiktok)](https://tiktok.com/@gedankenchronik)

## Differentiators

| Differentiator | How Gedankenchronik does it |
|---|---|
| ✅ **Quality gates** | Frame checks, speaker/scene verification, duration and CTA-rhythm gates must pass before publishing. |
| ⏱️ **Timed captions** | Word-timed subtitles with speaker labels, masthead and luxury typography, synced to the spoken line. |
| 🎙️ **Natural voice, no speedup** | Two-voice TTS at natural pacing — no artificial speed-up; loudness matching and rhythm gates instead. |
| 🩸 **Verified wounds** | Every duel starts from a verified historical incident — researched, never invented. |
| ⚔️ **Two-voice duel** | Hook, thesis, counter, final strike and CTA in a five-scene structure, two distinct voices. |
| 🎨 **Generated scenes** | Every scene image generated for its exact sentence — meaning first, no library stock. |
| 🚀 **GPU render** | PyTorch / OpenCV / FFmpeg rendering with camera motion, golden dust and light effects. |
| 🕐 **Publishing at peak times** | Titles, captions and hashtags per platform, scheduled around peak viewing times. |
| 🖼️ **Thumbnails & covers** | Platform-specific thumbnails/covers in every publishing package. |

## What this pipeline does

| Stage | What happens |
|---|---|
| Research | A verified historical incident ("wound") is chosen for a philosopher duel — never invented. |
| Script | Hook, thesis, counter, final strike and CTA in a five-scene structure, two distinct voices. |
| Voices | Local / cloud text-to-speech with natural pacing, loudness matching and rhythm gates. |
| Scenes | Every scene image is generated for its exact sentence; meaning first, no library stock. |
| Captions | Word-timed subtitles, speaker labels, masthead and luxury typography. |
| Render | PyTorch / OpenCV / FFmpeg rendering with camera motion, golden dust and light effects. |
| Quality gates | Frame checks, speaker/scene verification, duration and CTA-rhythm gates before publishing. |
| Publishing | Titles, captions, hashtags and covers prepared per platform and peak time. |

## Architecture

```text
verified wound -> duel script -> two voices -> generated scenes
               -> timed captions -> GPU render -> quality gates
               -> platform packages (YouTube / Facebook / TikTok)
```

The engine is a single large Python module
(`src/unified_philosophy_engine.py`, ~18,900 lines, 361 functions) that grew
from daily production. It is published as a working production system, not as
a polished library — refactoring into modules is on the roadmap.

## What you can learn from this code

- Orchestrating LLM script generation with strict editorial rules
- Text-to-speech timing, subtitle chunking and loudness normalisation
- Generated-image scene pipelines with per-sentence visual verification
- GPU frame compositing with PyTorch, OpenCV and FFmpeg pipes
- Quality gates that stop a render instead of shipping a weak video
- Preparing one video package for several platforms with different rules

## Setup (without secrets)

```bash
python -m venv venv
pip install -r requirements.txt
cp .env.example .env   # fill in your own keys locally, never commit them
```

Required services are configured only through environment variables
(Azure OpenAI / Speech / Vision, Gemini). No keys, tokens or personal data
are included in this repository.

## Project status

Active production system for a real channel, published December 2026.
Honest limits: monolith structure, Windows-oriented paths, no automated
tests yet, and some assets (voices, fonts, portraits) are not included.

## Author

**Majd Alkhatib** — M.Sc. Electrical Engineering & Information Technology,
Leibniz University Hannover. GitHub: [@Majdalkhatib-eng](https://github.com/Majdalkhatib-eng)

## License

All rights reserved. Published for portfolio and learning review; please
ask before reusing code or brand assets commercially.
