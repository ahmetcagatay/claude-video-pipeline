# Cost guide

All prices are pay-as-you-go via fal.ai. No monthly fees. No minimums.

## Quick reference

| Task | Cheap option | Premium option |
|---|---|---|
| Transcribe 1 hour | Wizper ~$0.30 | ElevenLabs Scribe ~$0.60 |
| Generate 10s B-roll | Wan 2.5 ~$0.50 | Veo 3.1 ~$2.00 |
| Generate thumbnail | FLUX.1 dev ~$0.025 | FLUX.2 Pro ~$0.05 |
| 30s background music | Beatoven ~$0.30 | ACE-Step ~$0.15 |
| 30s voiceover | Kokoro ~$0.02 | ElevenLabs v3 ~$0.15 |
| 10s sound effects | MMAudio V2 ~$0.01 | ElevenLabs SFX ~$0.02 |
| Upscale 60s video | RealESRGAN ~$0.30 | Topaz ~$0.60-4.80 |
| Remove background (img) | rembg ~$0.01 | Bria RMBG ~$0.018 |
| Lip sync 30s | Kling ~$0.42 | Sync 2.0 ~$0.35 |
| FFmpeg compose | Near-zero | Near-zero |
| FFmpeg merge | Near-zero | Near-zero |

## Example project costs

### 5 Shorts from a 2-hour event recording

| Step | Tool | Cost |
|---|---|---|
| Transcribe 2 hours | Wizper | $0.60 |
| Extract 5 clips | FFmpeg Compose | ~$0.01 |
| Reframe to 9:16 | FFmpeg Compose | ~$0.01 |
| 5x background music (30s each) | Beatoven | $1.50 |
| 5x thumbnails | FLUX.2 Pro | $0.25 |
| Compose 5 final videos | FFmpeg Compose | ~$0.05 |
| **Total** | | **~$2.42** |

### 30s ad from scratch

| Step | Tool | Cost |
|---|---|---|
| Generate 6x 5s clips | Kling 2.5 Turbo | $2.10 |
| Generate 3 image frames | FLUX.2 Pro | $0.15 |
| 30s music | Beatoven | $0.30 |
| Sound effects | ElevenLabs SFX | $0.06 |
| Voiceover | ElevenLabs v3 | $0.15 |
| Compose | FFmpeg Compose | ~$0.01 |
| **Total** | | **~$2.77** |

### Premium 60s product intro

| Step | Tool | Cost |
|---|---|---|
| Generate 8x 8s clips | Veo 3.1 (with audio) | $12.80 |
| 5 thumbnails/overlays | FLUX.2 Pro + Recraft | $0.40 |
| 60s music | Beatoven | $0.60 |
| Voiceover | ElevenLabs v3 | $0.30 |
| Upscale to 4K | Topaz | $4.80 |
| Compose | FFmpeg Compose | ~$0.01 |
| **Total** | | **~$18.91** |

## Budget strategy

The CLAUDE.md prompt enforces a $100 budget with these rules:

1. **Drafts use cheap models** — Wan 2.5 for video, Kokoro for TTS, RealESRGAN for upscale
2. **Finals use premium models** — Veo 3.1 for video, ElevenLabs for TTS, Topaz for upscale
3. **Cost shown before expensive ops** — anything over $1 requires your approval
4. **Warning at 80%** — agent alerts you when $80 is spent
5. **All costs logged** — every API call tracked in `cost-log.md`

## How $100 breaks down

Conservative estimate with mixed cheap/premium usage:

| | Videos | Budget used |
|---|---|---|
| 50 Shorts from raw footage | ~$125 (cheap) | $50 |
| 10 premium ads from scratch | ~$30 (mixed) | $30 |
| 5 product intros | ~$50 (premium) | $20 |
| **Total: ~65 videos** | | **$100** |

Aggressive budget (all cheap models):

| | Videos | Budget used |
|---|---|---|
| 200+ Shorts from raw footage | all Wizper + FFmpeg + Beatoven | $100 |

The cheapest path (raw footage → cut → music → compose) costs roughly **$0.50 per Short**.
