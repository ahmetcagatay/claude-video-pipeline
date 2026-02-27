# fal.ai API reference

Complete list of all endpoints used in this pipeline, organized by category.

## Authentication

All requests use the same auth header:

```
Authorization: Key $FAL_KEY
```

## Base URLs

- **Synchronous**: `https://fal.run/{endpoint}`
- **Queue submit**: `https://queue.fal.run/{endpoint}`
- **Queue status**: `https://queue.fal.run/{endpoint}/requests/{id}/status`
- **Queue result**: `https://queue.fal.run/{endpoint}/requests/{id}`
- **File upload**: `https://fal.run/fal-ai/storage/upload`

## File upload

All inputs must be public URLs. Upload local files first:

```bash
curl -X POST "https://fal.run/fal-ai/storage/upload" \
  -H "Authorization: Key $FAL_KEY" \
  -F "file=@./my-video.mp4"
# Returns: { "url": "https://fal.media/files/..." }
```

---

## Transcription

### Wizper (`fal-ai/wizper`)

2x faster than Whisper v3 Large, same accuracy. Word-level timestamps.

```bash
curl -X POST "https://fal.run/fal-ai/wizper" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "audio_url": "https://...",
    "task": "transcribe",
    "language": "en",
    "chunk_level": "word"
  }'
```

**Parameters:**
- `audio_url` — URL of audio/video file (mp3, mp4, wav, webm, m4a)
- `task` — `transcribe` or `translate` (to English)
- `language` — ISO code or `auto` (99 languages supported)
- `chunk_level` — `none`, `segment`, or `word`
- `diarize` — `true` for speaker identification (extra cost)
- `num_speakers` — expected number of speakers (for diarization)
- `batch_size` — 1-64, higher = faster but more memory

**Cost:** ~$0.005/min

---

## Video editing (FFmpeg Suite)

### Compose (`fal-ai/ffmpeg-api/compose`)

The main workhorse. Multi-track timeline composition.

```bash
curl -X POST "https://fal.run/fal-ai/ffmpeg-api/compose" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "tracks": [
      {
        "id": "video-track",
        "type": "video",
        "keyframes": [
          {"url": "https://...", "timestamp": 0, "duration": 10},
          {"url": "https://...", "timestamp": 10, "duration": 15}
        ]
      },
      {
        "id": "music-track",
        "type": "audio",
        "keyframes": [
          {"url": "https://...", "timestamp": 0}
        ]
      }
    ],
    "resolution": "landscape",
    "fps": 30
  }'
```

**Parameters:**
- `tracks` — array of video/audio tracks with keyframes
- `resolution` — `square`, `portrait`, `landscape`, or `{width}x{height}`
- `fps` — 1-60
- `loudness_normalization` — `{target_lufs: -14, mode: "dynamic"}`
- `output_format` — `X264` (mp4), `VP9` (webm), `ProRes4444` (mov), `GIF`

**Cost:** Near-zero (compute-based)

### Merge Videos (`fal-ai/ffmpeg-api/merge-videos`)

```bash
curl -X POST "https://fal.run/fal-ai/ffmpeg-api/merge-videos" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "video_urls": ["https://...", "https://..."],
    "target_fps": 30,
    "resolution": "landscape"
  }'
```

### Merge Audio + Video (`fal-ai/ffmpeg-api/merge-audio-video`)

```bash
curl -X POST "https://fal.run/fal-ai/ffmpeg-api/merge-audio-video" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "video_url": "https://...",
    "audio_url": "https://..."
  }'
```

### Metadata (`fal-ai/ffmpeg-api/metadata`)

```bash
curl -X POST "https://fal.run/fal-ai/ffmpeg-api/metadata" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://..."}'
```

### Extract Frame (`fal-ai/ffmpeg-api/extract-frame`)

```bash
curl -X POST "https://fal.run/fal-ai/ffmpeg-api/extract-frame" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://...", "position": "middle"}'
```

`position`: `first`, `middle`, `last`

---

## Video generation

### Kling 2.5 Turbo Pro — Text-to-Video (`fal-ai/kling-video/v2.5-turbo/pro/text-to-video`)

Fast B-roll generation. No audio.

```bash
curl -X POST "https://queue.fal.run/fal-ai/kling-video/v2.5-turbo/pro/text-to-video" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "A cozy board game cafe with warm lighting, people laughing",
    "duration": 5,
    "aspect_ratio": "16:9"
  }'
```

**Cost:** $0.07/s | **Duration:** 5-10s | **Resolution:** 1080p

### Veo 3.1 (`fal-ai/veo3.1`)

Premium quality with built-in audio generation.

```bash
curl -X POST "https://queue.fal.run/fal-ai/veo3.1" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Cinematic shot of friends playing a board game, ambient cafe sounds",
    "aspect_ratio": "16:9"
  }'
```

**Cost:** $0.20/s (1080p), $0.40/s (4K) | **Duration:** ~8s | **Resolution:** up to 4K

### Wan 2.5 (`fal-ai/wan-25-preview/text-to-video`)

Budget-friendly option.

**Cost:** $0.05/s | **Duration:** 5-15s | **Resolution:** 480p-720p

### Kling 2.6 Pro — Image-to-Video (`fal-ai/kling-video/v2.6/pro/image-to-video`)

Animate a still image. Optional audio.

**Cost:** $0.07/s (no audio), $0.14/s (with audio)

---

## Video-to-video

### Sora 2 Remix (`fal-ai/sora-2/video-to-video/remix`)

Transform existing video with a text prompt.

**Cost:** ~$0.50/s

### Wan VACE Video Edit (`fal-ai/wan-vace-apps/video-edit`)

Prompt-driven editing: reframe, inpaint, outpaint.

**Cost:** ~$0.20/video

### Kling O1 Edit (`fal-ai/kling-video/o1/video-to-video/edit`)

Targeted region editing in video.

**Cost:** $0.168/s

---

## Image generation

### FLUX.2 Pro (`fal-ai/flux-pro/v2`)

Best for photorealistic thumbnails.

**Cost:** ~$0.05/img

### Recraft V4 (`fal-ai/recraft/v4/text-to-image`)

Best for vector art, logos, text overlays, brand-consistent design.

**Cost:** ~$0.04/img

### FLUX Kontext (`fal-ai/flux-pro/kontext`)

Edit existing images with text instructions.

**Cost:** $0.04/img

### Ideogram V3 (`fal-ai/ideogram/v3`)

Best for precise text rendering in images.

**Cost:** ~$0.04/img

---

## Background removal

### Bria RMBG (`fal-ai/bria/background/remove`)

Image background removal. Commercial-safe.

**Cost:** $0.018/img

### Bria Video BG Removal (`bria/video/background-removal`)

Video background removal without green screen.

---

## Audio generation

### Beatoven Music (`beatoven/music-generation`)

Royalty-free instrumental music. 100% copyright-clear.

```bash
curl -X POST "https://queue.fal.run/beatoven/music-generation" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Upbeat jazzy background music for a fun game night video",
    "duration": 30
  }'
```

**Genres:** jazz, electronic, ambient, hip-hop, latin, cinematic
**Cost:** ~$0.01/s

### ElevenLabs Sound Effects (`fal-ai/elevenlabs/sound-effects`)

**Cost:** $0.002/s

### MMAudio V2 (`fal-ai/mmaudio-v2`)

Generate audio synced to video content. Analyzes video frames to create matching SFX.

**Cost:** $0.001/s

### ACE-Step (`fal-ai/ace-step`)

Music with lyrics. Control structure with [verse], [chorus], [bridge] tags.

**Cost:** $0.005/s

### LAVA-SR (`fal-ai/lava-sr`)

Enhance muffled 16kHz audio to 48kHz with denoising.

---

## Text-to-speech

### ElevenLabs Eleven-v3 (`fal-ai/elevenlabs/tts/eleven-v3`)

Professional voiceover. Latest model.

**Cost:** ~$0.05/1K chars

### Dia TTS (`fal-ai/dia-tts`)

Dialogue with emotion, laughter, nonverbal cues.

**Cost:** ~$0.03/1K chars

### Chatterbox TTS (`fal-ai/chatterbox/text-to-speech`)

Zero-shot voice cloning from a 5-second sample. Emotion control.

**Cost:** ~$0.03/1K chars

### Kokoro (`fal-ai/kokoro/american-english`)

Fast and cheap. 5 languages (EN, FR, KR, JP, ZH).

**Cost:** $0.02/1K chars

---

## Video enhancement

### Topaz Video Upscale (`fal-ai/topaz/upscale/video`)

Professional-grade. Up to 4K. Frame interpolation available.

**Cost:** $0.01/s (≤720p), $0.02/s (720-1080p), $0.08/s (>1080p). Doubles for 60fps.

### Video Upscaler — RealESRGAN (`fal-ai/video-upscaler`)

Budget option. Per-frame upscaling with original audio preserved.

**Cost:** ~$0.005/s

---

## Lip sync

### Kling LipSync (`fal-ai/kling-video/lipsync/audio-to-video`)

Audio-driven lip movements.

**Cost:** $0.014/s

### Sync LipSync 2.0 (`fal-ai/sync-lipsync/v2`)

Professional lip sync on any video.

**Cost:** $0.70/min
