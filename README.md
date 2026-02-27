# claude-video-pipeline

An open-source agentic video production pipeline powered by Claude Code + Gemini + fal.ai.

Turn raw footage into publish-ready marketing videos through a conversation. No editing software. No drag-and-drop automation. Just a prompt.

## What this is

A `CLAUDE.md` prompt that turns Claude Code into an AI creative director. It:

- **Transcribes** your footage (Whisper, word-level timestamps)
- **Understands** the content — finds highlights, gets the tone
- **Cuts and reframes** clips (16:9 → 9:16 for Shorts)
- **Generates** music, sound effects, voiceover, thumbnails
- **Composes** the final video with multi-track audio mixing
- **Asks for your feedback** at every step

The cost of building this app is the prompt in `CLAUDE.md`. The cost of updating it is editing that prompt. Your only limit is your imagination and the open-source MCP ecosystem.

## Cost

| What you're making | Estimated cost |
|---|---|
| 5 Shorts from a 2-hour raw video | $2–5 |
| 30s ad from scratch (AI-generated) | $5–15 |
| 60s product intro with voiceover | $8–20 |

Total budget: **$100 gets you hundreds of videos.** Not a monthly fee — one-time API spend.

## Requirements

**Hardware:** Any MacBook M1 or above. That's it. Your laptop is the studio.

**Accounts (all free to start):**

1. [Claude Code](https://claude.ai/code) — Anthropic's CLI agent
2. [Gemini API key](https://aistudio.google.com) — for fast, cheap reasoning tasks
3. [fal.ai API key](https://fal.ai) — pay-as-you-go media APIs (600+ models)

## Quick start

```bash
# 1. Clone this repo
git clone https://github.com/ahmetcagatay/claude-video-pipeline.git
cd claude-video-pipeline

# 2. Set your API keys
export FAL_KEY="your-fal-api-key"
export GEMINI_API_KEY="your-gemini-api-key"

# 3. Open Claude Code
claude

# 4. Start talking
# "Here's a 2-hour event recording. Find the 5 best moments
#  and cut them into vertical Shorts with background music."
```

That's it. Claude Code reads the `CLAUDE.md` file automatically and becomes your video production agent.

## The pipeline

```
Raw Video
    │
    ▼
┌──────────────────────────────────┐
│  PHASE 1: UNDERSTAND             │
│  Whisper transcription           │
│  → Claude analyzes content       │
│  → Identifies highlights         │
│  → Writes creative brief         │
└───────────────┬──────────────────┘
                ▼
┌──────────────────────────────────┐
│  PHASE 2: CUT & PREP            │
│  FFmpeg Compose API              │
│  → Extract clips by timestamp    │
│  → Reframe 16:9 → 9:16          │
│  → Arrange timeline              │
└───────────────┬──────────────────┘
                ▼
┌──────────────────────────────────┐
│  PHASE 3: VISUAL ENHANCEMENT    │
│  FLUX.2 Pro → Thumbnails         │
│  Kling 2.5 → B-roll clips       │
│  Topaz → Upscale to 4K          │
└───────────────┬──────────────────┘
                ▼
┌──────────────────────────────────┐
│  PHASE 4: AUDIO                  │
│  Beatoven → Background music     │
│  MMAudio V2 → Synced SFX        │
│  ElevenLabs → Voiceover (30+)   │
│  LAVA-SR → Audio cleanup        │
└───────────────┬──────────────────┘
                ▼
┌──────────────────────────────────┐
│  PHASE 5: FINAL COMPOSE          │
│  FFmpeg Compose API              │
│  → Multi-track timeline          │
│  → Loudness normalization        │
│  → Export MP4 1080p              │
└───────────────┬──────────────────┘
                ▼
          ✅ Ready to publish
```

## Available tools (via fal.ai)

| Category | Models | Price range |
|---|---|---|
| Transcription | Wizper (Whisper v3) | ~$0.005/min |
| Video Editing | FFmpeg Suite (compose, merge, extract) | Near-zero |
| Video Generation | Kling 2.5, Veo 3.1, Wan 2.5 | $0.05–0.20/s |
| Video-to-Video | Sora 2 Remix, Wan VACE, Kling O1 | $0.07–0.50/s |
| Image Generation | FLUX.2 Pro, Recraft V4, Ideogram V3 | $0.03–0.05/img |
| Background Removal | Bria RMBG, BiRefNet | $0.01–0.02/img |
| Music | Beatoven, ACE-Step | $0.005–0.01/s |
| Sound Effects | ElevenLabs SFX, MMAudio V2 | $0.001–0.002/s |
| Text-to-Speech | ElevenLabs, Dia TTS, Chatterbox, Kokoro | $0.02–0.05/1K chars |
| Video Upscale | Topaz, RealESRGAN | $0.01–0.08/s |
| Lip Sync | Kling LipSync, Sync 2.0 | $0.014/s–$0.70/min |

## Project structure

When you start a project, the agent creates this structure:

```
project-name/
├── input/          # Raw source files
├── transcripts/    # Whisper outputs
├── brief.md        # Creative brief (agent writes this)
├── assets/
│   ├── clips/      # Cut video segments
│   ├── music/      # Generated music
│   ├── sfx/        # Sound effects
│   └── images/     # Thumbnails, overlays
├── timeline.json   # FFmpeg Compose timeline
├── output/         # Final rendered videos
└── cost-log.md     # Running cost tracker
```

## Use cases

- **Event highlights** — 2-hour event → 5 vertical Shorts in minutes
- **Product demos** — raw screencast → polished walkthrough with music and VO
- **Multilingual content** — one source video → same content in 10 languages
- **Ad creative testing** — 10 variations of a 15s ad for A/B testing
- **Internal comms** — meeting recording → 60s summary video for the team

## Customization

The `CLAUDE.md` file IS the pipeline. Want to change the behavior? Edit the prompt.

- Change the budget → update the budget section
- Add new tools → add endpoints to the capabilities list
- Change defaults → update the rules section
- Add MCP servers → Claude Code supports them natively

## What works today vs. what doesn't

**Production-ready:** transcription, smart cuts, music/SFX generation, voiceover (30+ languages), thumbnails, upscaling to 4K, multi-track composition

**Works with limitations:** AI video generation (5–10s clips), character consistency, style transfer

**Not ready yet:** long-form continuous AI video (>30s), perfect multilingual lip sync, real-time rendering

## License

MIT — use it however you want.

## Contributing

Open an issue or PR. Especially interested in:
- New fal.ai model integrations
- MCP server additions
- Workflow optimizations
- Real-world case studies

## Contact

Built by [Ahmet Cagatay](https://www.linkedin.com/in/ahmetcagatay). If you need a production-ready pipeline tailored to your brand and workflow, reach out.
