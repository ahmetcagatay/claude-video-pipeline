# Example conversations

Real examples of how to use the pipeline. Just paste these into Claude Code after setup.

---

## Example 1: Event highlights → Shorts

```
I have a 2-hour board game night recording at ./input/game-night.mp4

Find the 5 funniest/most engaging moments and turn them into vertical
Shorts (9:16) with background music. Keep the original audio for the
highlights, add upbeat background music underneath.

Target: Instagram Reels / YouTube Shorts / TikTok
```

What the agent does:
1. Uploads to fal storage
2. Transcribes with Wizper (word-level timestamps, Turkish)
3. Reads the full transcript, identifies 5 highlight moments with timestamps
4. Presents a creative brief: "Here are the 5 moments I picked and why..."
5. After your approval: cuts clips, reframes to 9:16, generates music
6. Composes 5 final Shorts
7. Estimated cost: ~$2-3

---

## Example 2: Product demo from screencast

```
I recorded a screencast of our new app feature at ./input/feature-demo.mp4
(8 minutes, no audio, just screen recording)

Turn this into a 60-second polished product demo with:
- Voiceover explaining the feature
- Background music
- Cut out the boring parts (loading screens, typos, etc.)
```

What the agent does:
1. Extracts frames and metadata
2. Analyzes the screen recording visually (via extracted frames)
3. Writes a voiceover script based on what's happening on screen
4. Generates voiceover with ElevenLabs
5. Cuts to the key moments, adds music underneath
6. Composes the final video
7. Estimated cost: ~$3-5

---

## Example 3: Ad from scratch (no footage)

```
Create a 30-second ad for a board game cafe called "OyunMu".

Concept: "Game nights shouldn't be complicated. Just show up."

Target audience: 25-35 year olds, urban, social
Tone: Warm, fun, inviting
Must include: people laughing, board games, cozy cafe atmosphere

End with our logo and "OyunMu — Where friends play"
```

What the agent does:
1. Writes a shot-by-shot script (6 scenes x 5s each)
2. Generates each scene with Kling 2.5 or Veo 3.1
3. Creates the logo end card with FLUX.2 Pro
4. Generates warm background music with Beatoven
5. Adds a voiceover with the tagline
6. Composes everything into a 30s ad
7. Estimated cost: ~$5-10

---

## Example 4: Multilingual content

```
I have a 60-second product intro in English at ./input/product-intro-en.mp4

Create versions in:
- Spanish
- French
- German
- Japanese

Keep the original video, just replace the voiceover and subtitles.
```

What the agent does:
1. Transcribes the English audio
2. Translates the script to each language (using Claude's translation)
3. Generates voiceover in each language with ElevenLabs Multilingual v2
4. Optionally applies lip sync with Kling LipSync
5. Composes 4 new versions
6. Estimated cost: ~$5-8

---

## Example 5: Meeting → summary video

```
Here's a 45-minute team meeting recording at ./input/weekly-standup.mp4

Create a 60-second summary video highlighting:
- Key decisions made
- Action items
- Any blockers mentioned

Add captions and a simple background music. This will be shared in Slack.
```

What the agent does:
1. Transcribes with speaker diarization
2. Identifies decisions, action items, blockers from the transcript
3. Cuts the relevant segments
4. Generates a concise voiceover summarizing the meeting
5. Adds captions and subtle background music
6. Composes a 60s summary
7. Estimated cost: ~$2-4

---

## Example 6: A/B test ad variations

```
I need to test different hooks for our 15-second ad.

Base concept: Board game cafe, fun night out.

Generate 5 variations with different:
- Opening hooks (different first 3 seconds)
- Music styles (upbeat, chill, dramatic, jazzy, electronic)
- Voiceover tones

Keep the same core footage/message, just vary the packaging.
```

What the agent does:
1. Creates 5 script variations with different hooks
2. Generates visuals for the varying opening scenes
3. Generates 5 different music tracks
4. Creates 5 voiceover variations
5. Composes 5 ad versions
6. Estimated cost: ~$8-15

---

## Tips

- **Start cheap**: Ask the agent to use budget models for the first draft, then upgrade to premium for the final version
- **Be specific about tone**: "upbeat and fun" vs "cinematic and dramatic" makes a big difference
- **Review at each phase**: The agent will show you intermediate results — give feedback early
- **Iterate on the brief**: The creative brief is the most important step. Take time to get it right before the agent starts generating
- **Use existing footage**: The cheapest path is always cutting from real footage rather than generating from scratch
