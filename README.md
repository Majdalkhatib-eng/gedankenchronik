# Gedankenchronik — AI Philosophy Video Pipeline

[![Gedankenchronik example video](https://i.ytimg.com/vi/5Dh1TM78JMQ/hqdefault.jpg)](https://www.youtube.com/watch?v=5Dh1TM78JMQ)

▶️ **[Watch an example: „Warum Zweifel der Anfang aller Philosophie ist“](https://www.youtube.com/watch?v=5Dh1TM78JMQ)**

**Gedankenchronik** is a German philosophy-duel video channel and the Python pipeline behind it: verified historical wounds, two-voice scripts, generated scenes, timed captions, GPU-accelerated rendering, quality gates and multi-platform publishing preparation.

This project was developed with AI assistance; Majd's role is product direction, system design, integration, testing, and editorial/quality decisions for the published videos.

[![YouTube](https://img.shields.io/badge/YouTube-GEDANKENCHRONIK-red?style=for-the-badge&logo=youtube)](https://youtube.com/@GEDANKENCHRONIK)
[![Facebook](https://img.shields.io/badge/Facebook-Gedankenchronik-blue?style=for-the-badge&logo=facebook)](https://facebook.com/gedankenchronik)
[![TikTok](https://img.shields.io/badge/TikTok-gedankenchronik-black?style=for-the-badge&logo=tiktok)](https://tiktok.com/@gedankenchronik)

## Differentiators

| Differentiator | Feature — how Gedankenchronik does it | Benefit |
|---|---|---|
| ✅ **Quality gates** | Frame checks, speaker/scene verification, duration and CTA-rhythm gates must pass before publishing. | Weak or broken renders are stopped before they reach the channel. |
| ⏱️ **Timed captions** | Word-timed subtitles with speaker labels, masthead and luxury typography, synced to the spoken line. | Viewers can follow who is speaking and read along word by word. |
| 🎙️ **Natural voice, no speedup** | Two-voice TTS at natural pacing — no artificial speed-up; loudness matching and rhythm gates instead. | Speech stays natural and evenly loud instead of rushed. |
| 🩸 **Verified wounds** | Every duel starts from a verified historical incident — researched, never invented. | The philosophical argument is grounded in a real historical event. |
| ⚔️ **Two-voice duel** | Hook, thesis, counter, final strike and CTA in a five-scene structure, two distinct voices. | Opposing positions are easy to distinguish and the argument has a clear arc. |
| 🎨 **Generated scenes** | Every scene image generated for its exact sentence — meaning first, no library stock. | Each visual matches the sentence being spoken instead of generic stock. |
| 🚀 **GPU render** | PyTorch / OpenCV / FFmpeg rendering with camera motion, golden dust and light effects. | Cinematic motion and effects are rendered as part of the pipeline. |
| 🕐 **Publishing at peak times** | Titles, captions and hashtags per platform, scheduled around peak viewing times. | Each platform gets its own package, timed for its audience. |
| 🖼️ **Thumbnails & covers** | Platform-specific thumbnails/covers in every publishing package. | The cover fits each platform's format instead of being reused unchanged. |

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

The engine is a single large Python module (`src/unified_philosophy_engine.py`) that grew from daily production. It is published as a working production system, not as a polished library — refactoring into modules is on the roadmap.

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

Required services are configured only through environment variables (Azure OpenAI / Speech / Vision, Gemini). No keys, tokens or personal data are included in this repository.

## Project status

Active production system for a real channel, published December 2026. Honest limits: monolith structure, Windows-oriented paths, no automated tests yet, and some assets (voices, fonts, portraits) are not included.

## Author

**Majd Alkhatib** — M.Sc. Electrical Engineering & Information Technology, Leibniz University Hannover. GitHub: [@Majdalkhatib-eng](https://github.com/Majdalkhatib-eng)

## License

All rights reserved. Published for portfolio and learning review; please ask before reusing code or brand assets commercially.
